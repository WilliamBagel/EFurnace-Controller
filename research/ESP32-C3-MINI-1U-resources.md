# ESP32-C3-MINI-1U / -H4 — KiCad research for `pcb-v1`

Compiled 2026-11-19. Every repository below was checked against GitHub's code-search
index and then against the raw file on the repo's default branch: the named file exists
and contains the part string shown. Caveats are called out where the default-branch
schematic differs from the indexed text.

Context: the current `EFurnace-Controller.kicad_sch` places a **Seeed XIAO ESP32C3**
(`XIAO_ESP32C3:xiao_esp32c3` / `xiao_esp32c3` footprint). This research is for moving
pcb-v1 to the SMD module listed in the Obsidian note `EFurnacePCB v1.md`.

## Read this first: which part you actually want

| Item | Verified fact |
|---|---|
| `-U` vs no `-U` | `ESP32-C3-MINI-1U` = external antenna connector; `ESP32-C3-MINI-1` = on-board PCB antenna. **Different land patterns — not interchangeable.** Many "ESP32-C3-MINI-1 KiCad board" repos are the non-U part. |
| Your note's "1UH4" | `ESP32-C3-MINI-1U-H4`: 4 MB flash, -40..105 °C, chip rev v0.4. Datasheet v2.2 marks `-N4` and `-H4` **NRND** (not recommended for new designs). |
| Recommended replacements | `ESP32-C3-MINI-1U-H4X` (-40..105 °C) or `-N4X` (-40..85 °C), chip rev v1.1, same 13.2 × 12.5 × 2.4 mm. **`-H4X` is the sensible pcb-v1 choice** if you want to keep the high-temp part. |
| Antenna connector | Datasheet §10.2: 3rd-generation connector, compatible with **Hirose W.FL, I-PEX MHF III, Amphenol AMC**. It is not the older full-size U.FL; some repos call it U.FL loosely — pick the matching pigtail. |
| Official CAD | `espressif/kicad-libraries`: `symbols/Espressif.kicad_sym`, `footprints/Espressif.pretty/ESP32-C3-MINI-1U.kicad_mod`, `3dmodels/espressif.3dshapes/ESP32-C3-MINI-1U.STEP`. Library targets KiCad 10 (local `kicad-cli` is 10.0.8). |

Sources: [datasheet v2.2 (HTML)](https://documentation.espressif.com/esp32-c3-mini-1_datasheet_en.html),
[PDF](https://www.espressif.com/sites/default/files/documentation/esp32-c3-mini-1_datasheet_en.pdf),
[Espressif KiCad libraries](https://github.com/espressif/kicad-libraries).

## Official boards and reference designs (public)

- **ESP32-C3-MINI-1U Reference Design v1.1** — listed on Espressif's
  [technical documents page](https://www.espressif.com/en/support/download/documents/modules)
  (row "ESP32-C3-MINI-1U Reference Design", 2021-04-16) as schematics, PCB layout,
  gerber and BOM. Direct download:
  [ESP32-C3-MINI-1U_Reference_Design.zip](https://www.espressif.com/sites/default/files/documentation/ESP32-C3-MINI-1U_Reference_Design.zip)
  — the old URL now redirects to Espressif's JS documentation portal, so click it from
  a browser (plain `curl` gets the portal HTML, not the ZIP). Extracted locally in
  `tmp/official/`. Contents: `01_Schematic/SCH_ESP32-C3-MINI-1U_V1.1_20210414.pdf`
  and `.DSN` (OrCAD Capture), `02_PCB/*.pcb` / `.asc` (PADS) / PDF, a full gerber set,
  and `05_BOM/BOM(V0.2)_ESP32-C3-MINI-1U.xls`. The schematic PDF explicitly shows
  `ESP32-C3-MINI-1U` and an `IPEX` antenna. **This is the most authoritative -U design
  available**; it is not a KiCad project, but the schematic and land pattern are the
  manufacturer's own.
- **ESP32-C3-DevKitM-1 / -1U** — Espressif's entry-level dev board is sold as
  `ESP32-C3-DEVKITM-1U` with the U.FL antenna module; see the
  [user guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c3/esp32-c3-devkitm-1/index.html),
  which states the board is based on `ESP32-C3-MINI-1` or `ESP32-C3-MINI-1U`.
  Public documents: [schematic PDF](https://dl.espressif.com/dl/schematics/SCH_ESP32-C3-DEVKITM-1_V1_20200915A.pdf),
  [PCB layout PDF](https://dl.espressif.com/dl/schematics/PCB_ESP32-C3-DEVKITM-1_V1_20200915AA.pdf).
  Caveat verified by extracting the PDF text: the downloadable schematic is labelled
  `ESP32-C3-MINI-1` (PCB-antenna), not -U; Espressif has no separately published -U
  devkit schematic that I could find.
- **Arduino Portenta C33** — a real production board built on `ESP32-C3-MINI-1U`
  ([board page](https://docs.arduino.cc/hardware/portenta-c33/),
  [schematic PDF](https://docs.arduino.cc/resources/schematics/ABX00074-schematics.pdf),
  [docs source](https://github.com/arduino/docs-content/blob/main/content/hardware/pro/boards/portenta-c33/tutorials/user-manual/content.md)).
  PDF text confirms `ESP32-C3-MINI-1U` as U3 with EN, USB D± and UART signals. Note it
  uses the C3 as a Wi-Fi/BLE co-processor to a Renesas RA4M1, not as the main MCU —
  still useful for seeing how a commercial board hooks up the -U module.
- The older **ESP32-C3-MINI-1 (non-U) reference design** is also public as a direct ZIP:
  [esp32-c3-mini-1_reference_design.zip](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/_downloads/644c53c1098d6fe9bd456f5016278b77/esp32-c3-mini-1_reference_design.zip)
  (same file types: OrCAD DSN, PADS PCB/ASC, gerbers, BOM). Saved locally for
  comparison; do not confuse it with the -U package above.

## Best example projects — actual `-U` variant in a KiCad schematic

1. **koggertech/Kogger_UART_WiFi_Bridge** — [repo](https://github.com/koggertech/Kogger_UART_WiFi_Bridge),
   [hardware README](https://github.com/koggertech/Kogger_UART_WiFi_Bridge/blob/main/hardware/README.md),
   [`WiFi_UART_Bridge_v3.kicad_sch`](https://github.com/koggertech/Kogger_UART_WiFi_Bridge/blob/main/hardware/WiFi_UART_Bridge_v3.kicad_sch).
   KiCad 10, MIT, manufactured 4-layer board. U1 is `ESP32-C3-MINI-1U` with U.FL connector;
   EN has 10 kΩ pull-up + 1 µF to GND; GPIO2/8/9 strapping pull-ups; BOOT button on GPIO9;
   TI LMZM23601V3 4–36 V → 3.3 V; USB Serial/JTAG on GPIO18/19 broken out to bottom test
   pads. Project-local `ESP32-C3-MINI-1U.kicad_mod` and symbol library. Hardware README
   documents how schematic/board were cross-checked against fab files. **Closest match to
   your "USB-C flashing + 9–12 V → 5 V → 3.3 V" plan.**

2. **dragonlock2/OSRO** — [repo](https://github.com/dragonlock2/OSRO) (Apache-2.0),
   [`hardware/hardware.kicad_sch`](https://github.com/dragonlock2/OSRO/blob/main/hardware/hardware.kicad_sch),
   [`thermocouple.kicad_sch`](https://github.com/dragonlock2/OSRO/blob/main/hardware/thermocouple.kicad_sch),
   [`heater.kicad_sch`](https://github.com/dragonlock2/OSRO/blob/main/hardware/heater.kicad_sch),
   [`ZCD.kicad_sch`](https://github.com/dragonlock2/OSRO/blob/main/hardware/ZCD.kicad_sch).
   **Open-source reflow-oven controller** — the closest system-level analogue to a furnace
   controller. Instance U on the root sheet has `Value = ESP32-C3-MINI-1U` and
   `Footprint = Espressif:ESP32-C3-MINI-1U` (the embedded `lib_symbols` cache still says
   `-1`, so check the instantiated value, not just the library symbol). Thermocouple sheet:
   **MAX6675 in SO-8** with 100 nF + 10 kΩ, SPI to the module. Heater sheet: MOC3021SM
   opto-TRIAC + BTA41-600B. ZCD: SFH620A-2X007T. Power: IRM-03-5 5 V supply → AZ1117-3.3.
   KiCad 7-era file format; still opens in KiCad 10.

3. **Adityawadpalliwar/smart-hydration-reminder-PCB** —
   [`dehydration_reminder.kicad_sch`](https://github.com/Adityawadpalliwar/smart-hydration-reminder-PCB/blob/main/dehydration_reminder.kicad_sch).
   Uses the exact **`ESP32-C3-MINI-1U-H4`** ordering code plus
   `Connector:USB_C_Receptacle_USB2.0_16P`. Small project, no license; useful as a
   literal -H4 netlist/footprint reference rather than a design guide.

4. **illdefined/phq-u** — [`control.kicad_sch`](https://github.com/illdefined/phq-u/blob/main/control.kicad_sch)
   and sibling repo [illdefined/tbusw](https://github.com/illdefined/tbusw)
   (`control.kicad_sch` / `tbusw.kicad_sch`). `phq_Module:ESP32-C3-MINI-1U` with USB-C
   receptacle and step-down supply; a compact, readable hierarchical sheet example.

5. **TannerNelson16/intellikeep** —
   [`IntelliKeep.kicad_sch`](https://github.com/TannerNelson16/intellikeep/blob/master/schematic_pcb/IntelliKeep/IntelliKeep.kicad_sch)
   + matching `.kicad_pcb`. Schematic value `ESP32-C3-MINI-1U-N4`, board footprint
   `RF_Module:ESP32-C3-MINI-1U` — a convenient schematic-to-board pairing to compare
   against your own netlist.

6. **rubenbaldewsing/VINDRIKTNING-ESP32-C3** —
   [`_layouts/default/default.kicad_pcb`](https://github.com/rubenbaldewsing/VINDRIKTNING-ESP32-C3)
   (MIT), and **rubenbaldewsing/ato-library** —
   [`esp32_c3_mini_ufl_driver.kicad_pcb`](https://github.com/rubenbaldewsing/ato-library/blob/main/packages/esp32c3/layouts/esp32_c3_mini_ufl_driver/esp32_c3_mini_ufl_driver.kicad_pcb).
   Both carry `Partnumber = ESP32-C3-MINI-1U-H4` — good for checking the -H4 land pattern
   and U.FL placement. These are atopile-generated KiCad layouts rather than handwritten
   schematics.

7. **TL-Embedded/Winglet-ESP-HW** — [`esp.kicad_sch`](https://github.com/TL-Embedded/Winglet-ESP-HW/blob/master/esp.kicad_sch),
   `U_MCU:ESP32-C3-MINI-1U-N4`. Small wireless node schematic.

8. **denorath-sys/gridnet** —
   [`main-board.kicad_sch`](https://github.com/denorath-sys/gridnet/blob/main/hardware/pcb/main-board/main-board.kicad_sch),
   [`gridnet_parts.kicad_sym`](https://github.com/denorath-sys/gridnet/blob/main/hardware/pcb/main-board/gridnet_parts.kicad_sym),
   generated by `hardware/pcb/main-board/kicad_gen/{build_schematic,build_pcb,build_library}.py`.
   `-U` part + USB-C receptacle; interesting if you ever want to generate the schematic
   from code instead of hand-placing it.

9. **ConnorRigby/GD32-Devboard** —
   [`hardware/wireless.kicad_sch`](https://github.com/ConnorRigby/GD32-Devboard/blob/master/hardware/wireless.kicad_sch),
   `U_ESP32-C3-MINI-1U-N4` with footprint `XCVR_ESP32-C3-MINI-1U-N4`. Older (2023) but
   a clean example of the module as a peripheral on a larger board.

Other verified -U examples, lower priority: `pcbcupid/Lora-Wireless-Sensor-Network`
(schematic uses `ESP32-C3-MINI-1U-N4`), `5aji/telem3` (`Espressif:ESP32-C3-MINI-1U`
footprint), `mazyacin/Our-Air` (master + node, `-U-N4`), `jet1971/logger_2_kicad`.

## Useful, but PCB-antenna (`-1`, no U) — borrow the circuitry, not the footprint

- **74th/esp32-dev-boards** — [repo](https://github.com/74th/esp32-dev-boards) (MIT),
  [`ESP32-C3-MINI-1/`](https://github.com/74th/esp32-dev-boards/tree/main/ESP32-C3-MINI-1)
  with `.kicad_sch`, `.kicad_pcb`, BOM and PDF/kicanvas links. Minimal C3 module dev board:
  USB-C 12-pin, **R6/R7 = 5.1 kΩ CC pull-downs**, two tactile buttons (BOOT/RESET),
  AMS1117-3.3, 10 µF + 100 nF decoupling, blue LED on GPIO. Verify the part is the
  non-U variant before copying any RF/land-pattern geometry; the digital/power circuitry
  is directly reusable.
- **XingdeToo/ESP32-C3-Mini** — [repo](https://github.com/XingdeToo/ESP32-C3-Mini),
  KiCad 10 custom dev board with separate `ESP32Mini.kicad_sch` and
  `Project1_ESP32Mini.kicad_pcb`. Variant not verified — check before trusting as a -U example.

## Official resources

- [espressif/kicad-libraries](https://github.com/espressif/kicad-libraries) — symbol,
  footprint and 3D model; install via KiCad **Plugin and Content Manager** (PCM repository
  since v2.0.0). All footprints come from the recommended land patterns in the datasheets.
- [ESP32-C3-MINI-1 & -1U datasheet v2.2](https://documentation.espressif.com/esp32-c3-mini-1_datasheet_en.html)
  — §4 boot configurations, §8 module schematics, §9 peripheral schematics,
  §10.2 antenna connector, §11.1 land pattern (Figure 11-2 is the **-U** pattern),
  §11.2 module placement / antenna keep-out.
- [ESP32-C3 Hardware Design Guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/index.html)
  — schematic checklist and PCB layout rules (power, strapping, antenna, crystal/USB).
- [Related documentation and resources](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/related-documentation-and-resources.html)
  — links Espressif's ESP32-C3-MINI-1 reference design and the KiCad library.
- [Espressif Hardware Design Guidelines (PDF)](https://www.espressif.com/sites/default/files/documentation/esp32_hardware_design_guidelines_en.pdf).

## Circuit notes to carry into `EFurnace-Controller` pcb-v1

Verified from the projects above, not invented:

- **EN / reset:** 10 kΩ pull-up to 3.3 V and 1 µF to GND for a clean power-on delay
  (Kogger v3). Expose RESET if you have room.
- **Strapping:** GPIO2, GPIO8, GPIO9 each get a 10 kΩ pull-up; BOOT button pulls GPIO9
  low (Kogger v3). GPIO9 low at reset = download mode.
- **Flashing:** the C3 has only fixed USB Serial/JTAG (no USB OTG). GPIO18 = D−,
  GPIO19 = D+; no CH340/CP210x needed. If you use a USB-C receptacle, the CC pins need
  5.1 kΩ pull-downs (74th dev board). Kogger simply brings D−/D+ to bottom test pads —
  a cheap, proven alternative to a full USB-C connector.
- **Power:** module supply 3.0–3.6 V; TX current peaks ~290–350 mA (DigiKey/datasheet),
  so size the 5 V → 3.3 V regulator with margin. Kogger uses a 4–36 V buck to 3.3 V;
  your 9–12 V → 5 V → 3.3 V chain needs the same headroom check.
- **Thermocouple:** OSRO's MAX6675 (SO-8, SPI, 100 nF + 10 kΩ) is a proven starting
  point matching your note's "8 pin SO-8 MAX package / SPI for MAX". If you choose
  MAX31855 instead, compare pinouts before reusing the sheet.
- **RF:** keep copper out from under the module antenna area per datasheet §11.2;
  the -U part moves the radiator off the PCB, but the connector/keep-out still matters.

## Verification notes / traps found

- GitHub code search indexes text that can lag the default branch. For OSRO the index
  and current `main` file both show the -U instance value, but the embedded library
  symbol is `-1`; a value-only grep can mislead in either direction.
- A repo named "ESP32-C3-Mini" is not necessarily the `-U` part — `tnush2106/esp32_c3_mini_devkit`
  actually places `RF_Module:ESP32-C3-WROOM-02`, for example.
- `-H4` is **not** the recommended ordering code any more; use `-H4X` for new designs
  if the 105 °C rating matters.
