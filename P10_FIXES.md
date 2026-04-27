# P10 HUB75 1/4 Scan Rate – Setup Guide

This document describes the fixes and configuration options added to support
**P10 HUB75 panels** (32 × 16 pixels, 1/4 scan rate).

---

## What is a P10 panel?

P10 outdoor LED panels are commonly 32 × 16 pixels and use a **1/4 scan rate**:
only one quarter of the panel's rows is driven at any given moment.  In contrast,
indoor 64 × 32 HUB75 panels typically use 1/16 scan (16 row addresses).

| Panel     | Resolution | Scan rate | Active row addresses |
|-----------|-----------|-----------|---------------------|
| Standard  | 64 × 32   | 1/16      | 16                  |
| P10 / P5  | 32 × 16   | 1/4       | 4                   |

---

## Changes applied in this fork

### 1. Header (`ESP32-HUB75-MatrixPanel-I2S-DMA.h`)

| Addition | Description |
|----------|-------------|
| `IS_P10_1_4_SCAN(w, h)` | Compile-time / runtime macro – evaluates to `true` when the panel dimensions are 32 × 16. |
| `P10_LATCH_BLANKING` | Optimal latch-blanking constant (`1`) for P10 panels. |
| `HUB75_I2S_CFG::scan_rate` | Public field populated by `begin()` with `mx_height / MATRIX_ROWS_IN_PARALLEL`. For a 32 × 16 P10 panel configured directly this equals **8** (16 / 2); the physical 1/4-scan wiring is transparent to the DMA engine. When the VirtualMatrixPanel "doubled-width / halved-height" trick is used (64 × 8) the value is **4** (8 / 2). |
| `HUB75_I2S_CFG::getScanRate()` | Helper that returns `mx_height / MATRIX_ROWS_IN_PARALLEL`. |

### 2. `begin()` – automatic P10 detection

When `begin()` is called with a 32 × 16 panel configuration the library now
automatically (before calling `shiftDriver()`):

1. Logs `"P10 panel detected (32x16): 1/4 scan rate."` to the serial console.
2. Sets `m_cfg.driver = FM6126A` **if** the driver was still the default
   `SHIFTREG`.  This triggers the FM6126A / FM6127A chip initialisation
   sequence required by most P10 panels.
3. Sets `m_cfg.latch_blanking = 1` **if** it was still at the default value
   (`DEFAULT_LAT_BLANKING = 2`).  A value of 1 avoids ghost lines on P10
   panels.

Both overrides are *non-destructive*: if you explicitly set `driver` or
`latch_blanking` before calling `begin()` your values are kept unchanged.

### 3. `setupDMA()` – scan-rate logging

`setupDMA()` now logs the detected scan rate and the active panel configuration
(ROWS_PER_FRAME, driver, latch_blanking) so you can verify the panel was set
up correctly in the Arduino serial monitor / ESP-IDF log output.

---

## Minimum working example (P10 32 × 16)

```cpp
#include <ESP32-HUB75-MatrixPanel-I2S-DMA.h>

// P10 panel dimensions
#define PANEL_RES_X  32
#define PANEL_RES_Y  16
#define PANEL_CHAIN   1

// Optional – define your custom pin mapping
// HUB75_I2S_CFG::i2s_pins _pins = {R1, G1, B1, R2, G2, B2,
//                                   A, B, C, D, E, LAT, OE, CLK};

HUB75_I2S_CFG mxconfig(PANEL_RES_X, PANEL_RES_Y, PANEL_CHAIN /*, _pins */);

// The following are auto-applied by begin() for a 32×16 panel, but you can
// override them explicitly if needed:
//   mxconfig.driver        = HUB75_I2S_CFG::FM6126A;
//   mxconfig.latch_blanking = 1;
//   mxconfig.i2sspeed      = HUB75_I2S_CFG::HZ_10M;

MatrixPanel_I2S_DMA *dma_display = nullptr;

void setup() {
  Serial.begin(115200);

  dma_display = new MatrixPanel_I2S_DMA(mxconfig);
  if (!dma_display->begin()) {
    Serial.println("Panel init failed – check wiring!");
    while (true) {}
  }

  dma_display->setBrightness8(128);
  dma_display->clearScreen();
  dma_display->drawPixelRGB888(0, 0, 255, 0, 0); // red dot at origin
}

void loop() {}
```

---

## 1/4 scan coordinate remapping via VirtualMatrixPanel

Electrically, P10 panels wire pixels in a *doubled-width / halved-height*
topology.  If you see the display split or scrambled with the simple example
above you need to use the `VirtualMatrixPanel` / `VirtualMatrixPanel_T`
coordinate remapper:

```cpp
#include <ESP32-HUB75-MatrixPanel-I2S-DMA.h>
#include <ESP32-HUB75-VirtualMatrixPanel_T.hpp>

#define PANEL_RES_X  32
#define PANEL_RES_Y  16

// Configure the DMA layer as if the panel were TWICE as wide and HALF as tall
HUB75_I2S_CFG mxconfig(PANEL_RES_X * 2,   // doubled width
                        PANEL_RES_Y / 2,   // halved height
                        1 /* chain */);

MatrixPanel_I2S_DMA *dma_display = nullptr;

// VirtualMatrixPanel_T remaps the 32×16 virtual space to the real DMA layout.
// FOUR_SCAN_16PX_HIGH is the correct scan-type mapping for P10 32×16 panels.
using MyVPanel = VirtualMatrixPanel_T<CHAIN_NONE, ScanTypeMapping<FOUR_SCAN_16PX_HIGH>>;
MyVPanel *virtualDisp = nullptr;

void setup() {
  dma_display = new MatrixPanel_I2S_DMA(mxconfig);
  dma_display->begin();
  dma_display->clearScreen();

  virtualDisp = new MyVPanel(1, 1, PANEL_RES_X, PANEL_RES_Y);
  virtualDisp->init(*dma_display);

  virtualDisp->drawPixelRGB888(0, 0, 0, 255, 0); // green dot at (0, 0)
}

void loop() {}
```

> **Note:** When using the VirtualMatrixPanel approach the base DMA layer is
> configured with the *doubled width / halved height* trick, so P10
> auto-detection in `begin()` will **not** trigger (dimensions are 64 × 8, not
> 32 × 16).  Set `mxconfig.driver` and `mxconfig.latch_blanking` manually if
> your P10 panel requires FM6126A initialisation.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Display shows nothing | FM6126A chip not initialised | Set `mxconfig.driver = HUB75_I2S_CFG::FM6126A` explicitly |
| Ghost / trailing pixels | `latch_blanking` too high | Reduce to `1`: `mxconfig.latch_blanking = 1` |
| Display split / scrambled | 1/4-scan coordinate mapping missing | Use `VirtualMatrixPanel_T` with `FOUR_SCAN_16PX_HIGH` |
| Top/bottom halves swapped | Incorrect panel half addressing | Swap R1↔R2, G1↔G2, B1↔B2 in pin mapping |
| Colours wrong / washed out | I2S clock too fast | Try `mxconfig.i2sspeed = HUB75_I2S_CFG::HZ_8M` |

---

## Original library

Based on [mrfaptastic/ESP32-HUB75-MatrixPanel-I2S-DMA](https://github.com/mrfaptastic/ESP32-HUB75-MatrixPanel-I2S-DMA).
