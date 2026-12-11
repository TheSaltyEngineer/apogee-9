# Apogee-9 — 3D-Printed 9-Element 915 MHz OWA Yagi Antenna

**Apogee-9** is a lightweight, handheld/tripod-mountable **9-element 915 MHz OWA (Optimized Wideband Antenna) Yagi** designed for long-range model rocketry telemetry (LoRa, Featherweight, Eggfinder, TeleMetrum, and other US 902–928 MHz ISM links).

It features a 3-piece modular dovetail boom that fits standard desktop 3D printers, direct `50 Ω` coax feed (no gamma or hairpin match required), an ergonomic center-of-gravity pistol grip, and an integrated `1/4"-20` tripod mount.

> **[Launch Interactive 3D Viewer](https://thesaltyengineer.github.io/apogee-9/)** — Inspect the native `.sc` assembly directly in your browser (orbit, 17-body tree, exploded view, wireframe, X-ray, and dimensions) with zero `.stl` duplicates.

<p align="center">
  <img src="plots/apogee9_render.png" alt="Apogee-9 915 MHz Yagi CAD Render" width="780"/>
</p>

---

## Highlights & Measured Performance

Tested on a calibrated NanoVNA-H 4 (`900–945 MHz` 1-port SOL cal, `1000 Hz` IF bandwidth; wideband passband checked `750–1150 MHz`):

| Specification | Value |
|---|---|
| **Target Band** | **902 – 928 MHz** (US 915 MHz ISM / 33 cm) |
| **Topology** | 9-element OWA Yagi (1 Reflector, 1 Split Dipole DE, 7 Directors) |
| **Feed Impedance** | Direct `50 Ω` (no external matching network needed) |
| **Boom Length** | `594.7 mm` (`1.82 λ` at 915 MHz), 3-piece dovetail modular boom |
| **Measured VSWR (902–928 MHz)** | **≤ 1.24:1** across the entire ISM band (`> 98.8%` power accepted) |
| **Measured at 915.0 MHz** | **1.12:1 VSWR** · `−25.0 dB` Return Loss · `44.7 + j0.1 Ω` |
| **Best Match** | **1.01:1 VSWR** · `−44.5 dB` Return Loss at `922.4 MHz` (`49.6 − j0.4 Ω`) |
| **VSWR ≤ 1.5:1 Bandwidth** | **96 MHz** (`842 – 938 MHz`, `10.8%` fractional bandwidth) |
| **VSWR ≤ 2.0:1 Bandwidth** | **114 MHz** (`832 – 946 MHz`, `12.8%` fractional bandwidth) |
| **Estimated Forward Gain** | **~12.5 – 13.5 dBi** (~35°–40° 3 dB beamwidth) |

---

## Parts Catalog

| Part | SolidCraft File | Description | Interactive 3D |
|---|---|---|---|
| **Apogee-9 Full Assembly** | [`models/apogee_9.sc`](models/apogee_9.sc) | Complete 17-body parametric Yagi assembly (3-piece boom, crush-rib pins, pistol grip, 1/4"-20 bolt, and all 9 elements) | [View in 3D](https://thesaltyengineer.github.io/apogee-9/?model=apogee_9) |

### Opening & Editing
1. Download or launch **[SolidCraft](https://solidcraft.io)** (macOS, Windows, Linux, or Web).
2. Open [`models/apogee_9.sc`](models/apogee_9.sc) to inspect or modify sketches, tolerances, or element dimensions.
3. Export individual bodies directly to `.3mf` or `.stl` from SolidCraft when you're ready to slice and print.

---

## Bill of Materials (BOM)

### 3D-Printed Parts
- **Boom Sections (3):** Rear, Center, and Front dovetail-joined boom segments (`14 × 15 mm` cross-section, truss-lightened)
- **Locking Pins (2):** Press-fit square-core pins with crush ribs for Joint 1 and Joint 2
- **Pistol-Grip Handle (1):** `115 mm` contoured grip mounted at the center of gravity (`X = 258 mm`)

### Hardware & RF Components
| Qty | Part | Notes |
|---:|---|---|
| ~1.3 m total | **3.0 mm solid brass, copper, or aluminum rod** | Cut to lengths in the table below (`3.15 mm` printed holes; `1/8"` / `3.175 mm` rod also fits with light reaming) |
| 1 | **50 Ω coaxial pigtail** (SMA or RP-SMA) | RG-316, RG-58, or LMR-195/240; routed through the rear coax slot or bottom exit hole |
| 1 | **1/4"-20 hex nut** (`11.1 mm` across flats) | Drops into the `11.5 mm` hex pocket for standard camera tripod mounting |
| 1 | **Handle bolt & hex nut** (`9.3 mm` across flats nut) | Secures the pistol grip to the boom collar (`9.6 mm` printed nut slot) |
| 3–4 *(recommended)* | **Clip-on Mix 31 or Mix 43 ferrite beads** | Optional common-mode choke on the coax right behind the feedpoint pocket |
| — | **CA glue or 2-part epoxy** | Applied through the `2.8 mm` glue ports to lock elements permanently |

---

## Element Cut List & Boom Positions

All dimensions are for **`3.0 mm` diameter** elements (`0.0092 λ` at 915 MHz). The driven element (`DE`) is a **split dipole** consisting of two `75.46 mm` halves separated by a **`5.0 mm` center feed gap** (`155.92 mm` tip-to-tip).

| Element | Boom Position X (mm) | Spacing ΔX (mm) | Cut Length (mm) | Electrical Length (@ 915 MHz) |
|---|---:|---:|---:|---:|
| **Reflector (REFL)** | `0.00` | — | **159.05** | `0.485 λ` |
| **Driven Element (DE)** | `65.53` | `65.53` (`0.200 λ`) | **2 × 75.46** *(+ 5.0 mm gap)* | `0.476 λ` *(tip-to-tip)* |
| **Director 1 (D1)** | `90.10` | `24.57` (`0.075 λ`) | **140.23** | `0.428 λ` |
| **Director 2 (D2)** | `149.08` | `58.98` (`0.180 λ`) | **138.26** | `0.422 λ` |
| **Director 3 (D3)** | `219.52` | `70.44` (`0.215 λ`) | **136.32** | `0.416 λ` |
| **Director 4 (D4)** | `301.43` | `81.91` (`0.250 λ`) | **134.52** | `0.411 λ` |
| **Director 5 (D5)** | `393.17` | `91.74` (`0.280 λ`) | **132.95** | `0.406 λ` |
| **Director 6 (D6)** | `491.46` | `98.29` (`0.300 λ`) | **131.60** | `0.402 λ` |
| **Director 7 (D7)** | `594.67` | `103.21` (`0.315 λ`) | **130.43** | `0.398 λ` |

> **Why OWA?** The unusually tight `DE → D1` spacing (`24.57 mm` / `0.075 λ`) is the defining feature of an Optimized Wideband Antenna. It pulls the natural Yagi feed impedance up to `~50 Ω` and creates a broad, double-tuned passband that stays forgiving even with small build tolerances.

---

## Printing & Assembly Guide

### 1. 3D Printing Recommendations
- **Material:** PETG, ASA, or ABS (recommended for outdoor launch-field heat resistance; PLA works for mild temperatures). Avoid carbon-fiber-filled filaments for the boom, as conductive carbon fibers will detune and attenuate the antenna.
- **Layer height:** `0.20 mm` (the built-in breakaway mouse-ear adhesion pads are `0.40 mm` = 2 layers thick).
- **Walls / Infill:** 3–4 perimeters, 20–30% gyroid or grid infill for boom stiffness.
- **Built-in print aids:** The boom segments include `1.0 × 1.5 mm` bottom anti-warp relief slots and breakaway mouse-ear pads on the ends and dovetail forks — snap or trim the mouse ears off after printing.

### 2. Boom Assembly
1. Dry-fit the **Rear**, **Center**, and **Front** boom sections together at the two dovetail joints.
2. Press the two printed **crush-rib locking pins** into Joint 1 and Joint 2 (add a drop of CA glue if you want a permanent boom).
3. Insert the `1/4"-20` tripod hex nut into the underside hex pocket and attach the **pistol-grip handle** at `X = 258 mm` if using handheld.

### 3. Element Installation & Feedpoint Wiring
1. Cut all 9 rods to length (`±0.5 mm` accuracy is plenty; file the ends flat and deburr).
2. Slide `REFL` and `D1–D7` through their boom holes, centering each element symmetrically on the boom (`half-length` protruding on each side).
3. Slide the two `75.46 mm` driven-element halves (`DE Left` and `DE Right`) into the feedpoint pocket so they leave a **`5.0 mm` center gap** and measure `155.92 mm` tip-to-tip.
4. Strip ~`8–10 mm` of outer coax jacket, twist the braid, and solder the **center conductor** to one DE half and the **shield braid** to the other DE half with leads as short as possible. *(If using aluminum rods, use crimp ring terminals + small screws instead of solder.)*
5. Route the coax out through the rear coax slot or bottom coax hole and strain-relieve it with a zip tie or epoxy.
6. Apply a small drop of CA glue or epoxy into each `2.8 mm` glue port to lock the elements in place.
7. *(Recommended)* Snap **3–4 Mix 31 or Mix 43 ferrite beads** onto the coax right where it exits the boom to suppress common-mode shield currents and keep the radiation pattern symmetric.

---

## VNA Measurement Results

All raw Touchstone files are included in this repository:
- [`vna_data/apogee9_900_945MHz_cal.s1p`](vna_data/apogee9_900_945MHz_cal.s1p) — Calibrated in-band sweep (`900–945 MHz`, 401 pts)
- [`vna_data/apogee9_750_1150MHz_wideband.s1p`](vna_data/apogee9_750_1150MHz_wideband.s1p) — Wideband sweep (`750–1150 MHz`, 401 pts)

### Wideband VSWR (`800 – 1000 MHz`)
Shows the full double-tuned OWA passband (`878 MHz` & `922.4 MHz` dips), the shaded `902–928 MHz` US ISM band, and the upper director cutoff cliff above `~940 MHz`.

![Wideband VSWR 800-1000 MHz](plots/vswr_wideband.svg)

### Calibrated In-Band Return Loss & VSWR (`900 – 945 MHz`)

![In-Band Return Loss and VSWR 900-945 MHz](plots/return_loss_inband.svg)

### S11 Smith Chart & Complex Impedance (`900 – 945 MHz`)

![S11 Smith Chart 900-945 MHz](plots/smith_chart.svg)

![Complex Impedance R+jX 900-945 MHz](plots/impedance_rx.svg)

### Spot Frequency Table

| Frequency (MHz) | VSWR | Return Loss ($S_{11}$) | Impedance ($R + jX$) | Reflected Power |
|---:|---:|---:|---:|---:|
| **902.0** *(ISM low)* | 1.24:1 | −19.49 dB | `41.4 − j4.6 Ω` | 1.12% |
| **905.0** | 1.23:1 | −19.81 dB | `41.4 − j3.8 Ω` | 1.04% |
| **910.0** | 1.19:1 | −21.20 dB | `42.1 − j1.5 Ω` | 0.76% |
| **915.0** *(ISM center)* | **1.12:1** | **−25.01 dB** | **`44.7 + j0.1 Ω`** | **0.32%** |
| **920.0** | 1.05:1 | −32.92 dB | `47.8 + j0.1 Ω` | 0.05% |
| **922.4** *(Best match)* | **1.01:1** | **−44.54 dB** | **`49.6 − j0.4 Ω`** | **< 0.01%** |
| **925.0** | 1.05:1 | −32.69 dB | `51.6 − j1.7 Ω` | 0.05% |
| **928.0** *(ISM high)* | 1.12:1 | −25.08 dB | `54.0 − j4.2 Ω` | 0.31% |
| **935.0** | 1.35:1 | −16.62 dB | `56.8 − j14.4 Ω` | 2.18% |
| **945.0** | 1.90:1 | −10.18 dB | `41.4 − j28.4 Ω` | 9.59% |

---

## Tuning Notes for Builders

- **No tuning required for 902–928 MHz:** Built to the cut list above, the 3D-printed plastic boom dielectrically loads the element centers by ~2.5%, placing the `902–928 MHz` ISM band in the upper, high-gain portion of the `842–938 MHz` passband with VSWR ≤ `1.24:1`.
- **Re-centering higher (or adapting to another frequency):** If you want to shift the entire passband up by ~25 MHz (centering `865–962 MHz` on `915 MHz` with extra margin below the director cutoff), **shorten all 9 elements proportionally by ~2.5%** (`~3.5–4.0 mm` total, or `~1.8–2.0 mm` off each end). To scale for **868 MHz (EU ISM)**, scale all element lengths and boom spacings up by `915 / 868 ≈ 1.054×`.
- **VNA Bench Verification:** When checking your build on a VNA, point the antenna into open air away from metal desks and walls, and verify that sliding your hand along the coax does not shift the resonance (if it does, add ferrite choke beads at the feedpoint).
