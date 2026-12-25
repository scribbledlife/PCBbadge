# Phantom E-Ink & NFC Smart Badge

A custom wearable **e-ink + NFC PCB badge** built as my first hardware project for **Hack Club Phantom**.

Designed in **KiCad 10** as a symmetrical Cyber-Gothic Shield (`~98 mm × 74 mm`, 2-layer, `1.6 mm` FR-4), the board pairs a **Seeed Studio XIAO ESP32-C3** with a **Waveshare 2.13" SPI e-paper display** (`250 × 122`), two tactile navigation buttons, status/power LEDs, and a dedicated **copper-free NFC sticker zone** (`25 mm` `NTAG215`) so anyone can tap their phone to open my personal website—even with zero power!

![3D Isometric Render](renders/badge_iso.png)

| Front | Back |
| :---: | :---: |
| ![Top Render](renders/badge_top.png) | ![Bottom Render](renders/badge_bottom.png) |

---

## Features
- **Zero-power e-ink display:** Plug-in 8-pin SPI header for a `2.13"` Waveshare e-paper module—keeps showing my name, handle, QR code, and art even unplugged.
- **Passive NFC tap-to-link:** `25 mm` Ø target ring on the back labeled `WARD 20 // TAP`, backed by a dedicated copper/trace **keep-out zone (`NFC_KEEPOUT`)** on both `F.Cu` and `B.Cu` so an `NTAG215` sticker reads cleanly on phones.
- **Interactive controls:** Two tactile pushbuttons (`PREV` / `NEXT`) for cycling screens or triggering hidden button combos.
- **Indicators:** Controllable activity LED (`D1` / `ACT`) and always-on power indicator (`D2` / `PWR`).
- **Wearable outline:** Integrated rounded lanyard slot (`14 mm × 3.8 mm`) at the crown and flat bottom edge for clean USB-C cable access.
- **Custom artwork & exposed metal accents:**
  - *Cyberpunk: Edgerunners* — chamfered cyber-shield silhouette, exposed-copper hazard chevrons, HUD display bay brackets, `NC-2077`, `SANDEVISTAN // MK.V`, `MOON // 384,400 KM`
  - *Black Clover* — twin shoulder 5-leaf clover crests and `SURPASS YOUR LIMITS`
  - *Vinland Saga* — exposed-copper Norse diamond accents and `I HAVE NO ENEMIES.`
  - *Tokyo Ghoul* — geometric Higanbana (spider lily) reticle on the back, `WARD 20 // TAP`, `1000-7=?`, and `1000-7 = 993`

---

## Hardware & Bill of Materials (BOM)

| Ref | Qty | Part | Footprint | Notes |
| :--- | :---: | :--- | :--- | :--- |
| `U1` | 1 | Seeed Studio XIAO ESP32-C3 | `Seeed_XIAO:XIAO-ESP32-C3-DIP` | Microcontroller + USB-C flashing/power |
| `J1` | 1 | 1×8 Pin Header (2.54 mm) | `PinHeader_1x08_P2.54mm_Vertical` | Connects Waveshare 2.13" e-Paper SPI module |
| `SW1`, `SW2` | 2 | Tactile Pushbutton (6×6 mm) | `Button_Switch_THT:SW_PUSH_6mm` | `PREV` / `NEXT` buttons |
| `D1`, `D2` | 2 | 3 mm Through-Hole LED | `LED_THT:LED_D3.0mm` | `D1` = `ACT` (`D5`), `D2` = `PWR` (`3V3`) |
| `R1`, `R2` | 2 | 330 Ω Resistor (¼ W axial) | `R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` | Current-limiting resistors |
| — | 1 | Waveshare 2.13" e-Paper Module | *(off-board via `J1`)* | `250 × 122` SPI e-ink display |
| — | 1 | 25 mm `NTAG215` NFC Sticker | *(back keep-out ring)* | Holds personal website URL |

---

## Pin Mapping (`XIAO ESP32-C3`)

| XIAO Pin | ESP32-C3 GPIO | Net | Connects To |
| :--- | :--- | :--- | :--- |
| `3V3` | Power | `+3V3` | `J1` pin 1 (`VCC`), `R2` → `D2` (`PWR` LED) |
| `GND` | Ground | `GND` | `J1` pin 2 (`GND`), `SW1`/`SW2`, `D1`/`D2` cathodes, `B.Cu` ground pour |
| `D10` | `GPIO10` | `/EPD_DIN` | `J1` pin 3 (`DIN` / SPI MOSI) |
| `D8` | `GPIO8` | `/EPD_CLK` | `J1` pin 4 (`CLK` / SPI SCK) |
| `D7` | `GPIO20` | `/EPD_CS` | `J1` pin 5 (`CS`) |
| `D6` | `GPIO21` | `/EPD_DC` | `J1` pin 6 (`DC`) |
| `D1` | `GPIO3` | `/EPD_RST` | `J1` pin 7 (`RST`) |
| `D2` | `GPIO4` | `/EPD_BUSY` | `J1` pin 8 (`BUSY`) |
| `D3` | `GPIO5` | `/BTN_1` | `SW1` (`PREV`, active-low with `INPUT_PULLUP`) |
| `D4` | `GPIO6` | `/BTN_2` | `SW2` (`NEXT`, active-low with `INPUT_PULLUP`) |
| `D5` | `GPIO7` | `/LED_CTRL` | `R1` (330 Ω) → `D1` (`ACT` LED) → `GND` |
| `D0`, `D9`, `VBUS` | — | *Unconnected* | Unused / onboard `BOOT` button |

---

## Repository Files
- `phatom-badge.kicad_pro`, `phatom-badge.kicad_sch`, `phatom-badge.kicad_pcb` — Full KiCad 10 source project
- `phantom-badge-gerbers.zip` — Ready-to-upload JLCPCB manufacturing archive
- `gerbers/` — Individual Gerber (`.gtl`, `.gbl`, `.gto`, `.gbo`, `.gts`, `.gbs`, `.gtp`, `.gbp`, `.gm1`) and Excellon drill (`.drl`) files
- `renders/` — 3D renders and schematic PDF (`renders/schematic.pdf`)

## Verification
Verified in **KiCad 10.0.9**:
- **Schematic ERC:** `0` errors, `0` warnings
- **PCB DRC (`--refill-zones`):** `0` errors, `0` unconnected items, `0` schematic parity issues (`16` harmless warnings from the stock Seeed `U1` footprint silkscreen overlapping its own pads and 2 stock library mismatches)

---

## Fabrication Settings (JLCPCB)
Upload [`phantom-badge-gerbers.zip`](phantom-badge-gerbers.zip) with:
- **Layers:** `2`
- **Dimensions:** auto-detected (`~98 mm × 74 mm`)
- **PCB Thickness:** `1.6 mm`
- **PCB Color:** **Matte Black** (recommended so the exposed metal chevrons/diamonds and white silkscreen pop!) or standard green/purple
- **Surface Finish:** `HASL (with lead)` or `LeadFree HASL` *(budget-friendly)*

## Assembly Notes
1. Solder the **resistors** (`R1`, `R2`), **buttons** (`SW1`, `SW2`), **LEDs** (`D1`, `D2` — **flat edge / shorter leg goes to `GND`**), **8-pin header** (`J1`), and **XIAO ESP32-C3** (`U1`, USB-C facing down).
2. Mount the `2.13"` e-paper module using female headers/standoffs so there is a small air gap in front of the `NFC STICKER` area.
3. Stick a **25 mm `NTAG215` NFC sticker** inside the back circle labeled `WARD 20 // TAP`, and write your website URL using any phone NFC app (like NFC Tools).

---

*Built for **Hack Club Phantom** — open source under the MIT vibe: learn, remix, and build your own!*
