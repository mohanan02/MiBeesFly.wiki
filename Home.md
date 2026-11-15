# MiBeesFly 🐝 — Project Wiki(TEST)

![Status](https://img.shields.io/badge/STATUS-WORK%20IN%20PROGRESS-E60026?style=plastic&labelColor=0D0D0D&logo=github&logoColor=white)
![Phase](https://img.shields.io/badge/PHASE-SCHEMATIC%20DESIGN-1E90FF?style=plastic&labelColor=0D0D0D)
![MCU](https://img.shields.io/badge/MCU-STM32F767ZI-03234B?style=plastic&labelColor=0D0D0D&logo=stmicroelectronics&logoColor=white)
![EDA](https://img.shields.io/badge/EDA-KiCad-314CB0?style=plastic&labelColor=0D0D0D&logo=kicad&logoColor=white)
![Firmware](https://img.shields.io/badge/Firmware-C%20%7C%20STM32CubeIDE-00599C?style=plastic&labelColor=0D0D0D&logo=c&logoColor=white)

**I'm building a flight controller from scratch.** A carrier module I'm designing in KiCad, built around an STM32 NUCLEO-F767ZI, running C firmware I'm writing in STM32CubeIDE, flying a 450-class quadcopter. The plan is to fuse GPS, compass, optical flow, lidar and barometer so it holds position without drifting — indoors and out.

*Last updated: 16 November 2026*

---

## 📊 Where I'm at right now

**Short version: the design is done on paper. I've picked every major part, drawn the full system architecture, and the next thing I touch is KiCad.** No schematic yet, no firmware yet.

```
Overall progress   █████░░░░░░░░░░░░░░░   ~25%
```

| # | Phase | Progress | Where I'm at |
|---|---|---|---|
| 0 | Research & parts procurement | `█████████░` 95% | 13 orders, NZ$960 spent |
| 1 | Platform & architecture definition | `█████████░` 90% | **Done** — see [Architecture.md](https://github.com/mohanan02/MiBeesFly/blob/main/%281%29HIghLevelDesign%26%28NOTES%29/Architecture.md) |
| 2 | Carrier schematic (KiCad) | `░░░░░░░░░░` 0% | **What I'm starting next** |
| 3 | PCB layout & fabrication | `░░░░░░░░░░` 0% | Not started |
| 4 | Assembly & soldering | `░░░░░░░░░░` 0% | Not started |
| 5 | Board bring-up | `░░░░░░░░░░` 0% | Not started |
| 6 | Sensor drivers (C / CubeIDE) | `░░░░░░░░░░` 0% | Not started |
| 7 | Attitude estimation & stabilised flight | `░░░░░░░░░░` 0% | Not started |
| 8 | Sensor fusion & position hold | `░░░░░░░░░░` 0% | Not started |

Tracked issue by issue in [Issues](https://github.com/mohanan02/MiBeesFly/issues) and [Milestones](https://github.com/mohanan02/MiBeesFly/milestones).

---

## 🏗️ My design

[![MiBeesFly high-level design](https://raw.githubusercontent.com/mohanan02/MiBeesFly/main/%281%29HIghLevelDesign%26%28NOTES%29/MiBeesFly_HighLevelDesign_v0.1_web.png)](https://raw.githubusercontent.com/mohanan02/MiBeesFly/main/%281%29HIghLevelDesign%26%28NOTES%29/MiBeesFly_HighLevelDesign_v0.1.png)

*High-level design v0.1 — click for full resolution.*

The full write-up, including a Mermaid version of this diagram, is in **[Architecture.md](https://github.com/mohanan02/MiBeesFly/blob/main/%281%29HIghLevelDesign%26%28NOTES%29/Architecture.md)**. The short version:

### Compute
**NUCLEO-F767ZI** — STM32F767ZIT6, Cortex-M7 with a double-precision FPU, on-board ST-LINK/V2-1. I picked it because my fusion filter and control loops are floating-point heavy, and hardware double precision saves me from numerical problems I'd hit on an M4. The Nucleo-144 also brings nearly every pin out on the ST Morpho headers, which is what makes my carrier-board approach work.

### Power
Both logic rails come from **dedicated DC-DC converters**, not from the ESC BECs:

| Rail | Source | Feeds |
|---|---|---|
| 14.8 V | 4S LiPo, XT60 | 4× ESC, both bucks |
| 5 V | DFR1015 buck #1 | All 5 V modules |
| 3.3 V | DFR1015 buck #2 | The Nucleo |

I did it this way so I'm not paralleling four ESC UBECs — small differences in their regulation would set up circulating currents between them. **Consequence I need to remember at build time: the red wire on all four ESC servo leads stays disconnected.**

### Interfaces

| Interface | Peripheral |
|---|---|
| SPI 1 | BMI323 IMU (Shuttle Board 3.0) |
| SPI 2 | SD card module — blackbox logging |
| I²C | MMC5983MA magnetometer + BMP390 barometer |
| USART 1 | RP1 V2 ExpressLRS receiver (CRSF) |
| USART 2 | Beitian BE-882i GNSS (UBX/NMEA) |
| USART | Matek 3901-L0X optical flow + lidar (MSP) |
| CAN FD | TCAN3403DRQ1 transceiver |
| PWM ×4 | ESC outputs |

---

## ✅ What I've done so far

**I've chosen every major part.** Compute, IMU, power conversion, CAN transceiver and logging are all settled, and most of it is bought.

**I've designed the whole system on paper.** Power tree, interface allocation and the full block diagram are written up in `Architecture.md`. The schematic is now implementation work rather than design work, which was the whole point of doing this step properly.

**I picked the BMI323 as my IMU** — on a Bosch Shuttle Board 3.0, so I can bring it up and evaluate it before I commit a footprint to copper.

**I added two things that weren't in the original plan:** a **TCAN3403DRQ1 CAN FD transceiver** for expansion, and an **SD card module on SPI 2** for blackbox logging. Tuning PIDs without logs is guesswork, so the SD card earns its place early.

**I settled the propeller question.** I'm running **APC 1147** rather than dropping to 1047 — I chose the low-Kv 880 KV motor specifically so I could swing a larger, slower-turning prop, which is more efficient in hover.

**I've gathered the ST reference documentation** — UM1974, DB3171 and the MB1137 Altium source, all committed under `(1)HIghLevelDesign&(NOTES)/STMN32UCLEOBOARD/`.

**I've set up proper project tracking** — 33 issues across 9 milestones.

---

## ⚠️ What's still open

| | Item | Why it matters |
|---|---|---|
| 🔴 | **Verify 1147 current draw** | My low-Kv reasoning is sound, but I still need to check sustained current per motor against SunnySky's thrust table and measure it on the bench. 11 in on 4S is where the X2216 gets closest to its limit |
| 🔴 | **Nothing is on my CAN bus yet** | I have the transceiver but haven't decided what it talks to. That decides termination, connectors, and whether a 120 Ω resistor belongs on the carrier |
| 🟠 | **IST8310 vs MMC5983MA** | The BE-882i has its own compass. Do I use it, ignore it, or fuse both? And does its I²C conflict with my bus? |
| 🟠 | **Morpho vs Zio mating** | With two SPIs, shared I²C, three UARTs, CAN FD and four timer outputs, Zio may be too tight on pins |
| 🟡 | **PWM vs DShot** | My 40 A ESCs are generic and may be PWM-only. Need to confirm before I commit timer allocation |
| 🟡 | **Mass and thrust budget** | A Nucleo-144 is heavier than a commercial FC — I need to confirm thrust-to-weight stays near 2:1 |

**Still to buy:** BMI323 shuttle board and SD module aren't on an order yet, and I still have no **LiPo balance charger** — which blocks every powered test, not just flight.

---

## 🗺️ My roadmap

**M1 — High-Level Design** ✅ *essentially complete*
**M2 — Schematic Complete** ← *next*
**M3 — PCB Layout Complete**
**M4 — Fabrication & Parts Ordered**
**M5 — Assembly & Soldering**
**M6 — Board Bring-Up** — rails metered on a current-limited supply before the Nucleo ever goes in
**M7 — Sensors Online**
**M8 — Stabilised Flight** — first hover
**M9 — Autonomous Position Hold** — the reason I'm building this

---

## 🔧 My hardware

### Sensors
| Sensor | Part | Bus | Status |
|---|---|---|---|
| IMU | Bosch BMI323, Shuttle Board 3.0 | SPI 1 | ✅ Selected — not ordered |
| GNSS + compass | Beitian BE-882i | USART 2 | Ordered |
| Optical flow + lidar | Matek 3901-L0X | USART | Ordered |
| Magnetometer | MMC5983MA ×2 | I²C | Awaiting delivery |
| Barometer | BMP390 ×2 | I²C | Awaiting delivery |
| Logging | SD card module | SPI 2 | ✅ Selected — not ordered |

### Airframe & power
| | |
|---|---|
| Frame | F450-class carbon fibre, 4-axle |
| Motors | SunnySky X2216 880 KV ×4 |
| ESCs | 40 A, 2–4S ×4 (+1 spare) — UBEC unused |
| Battery | 4S 5200 mAh 120C LiPo, XT60 (~376 g) |
| Radio | RadioMaster Pocket (ELRS) + RP1 V2 receiver |
| Props | APC 1147 carbon fibre |
| Power conversion | 2× DFR1015 multi-output buck |
| CAN | TCAN3403DRQ1 transceiver |

---

## 💰 What I've spent

**NZ$960** across 13 orders, parts and shipping included.

**Already had:** 18650 cells for the transmitter.

**Still to buy:** BMI323 shuttle board, SD card module, LiPo balance charger, FPV camera, VTX and antenna, goggles or a phone receiver, and assembly bits (battery strap, XT60 connectors, GPS mast, vibration dampers, LiPo bag, wire, heat shrink).

Everything's tracked in `(4)Drone_Build_ComponentsList.xlsx`.

---

## 📁 How I've laid out the repo

```
(1)HIghLevelDesign&(NOTES)/
    Architecture.md              Full system design + block diagram
    MiBeesFly_HighLevelDesign_v0.1.png       My original drawing
    MiBeesFly_HighLevelDesign_v0.1_web.png   Downscaled copy for pages
    MiBeesFly_NOTES.docx         My working notes
    STMN32UCLEOBOARD/            ST reference docs + MB1137 Altium source
(2)Hardware/
    MiBeesFly_FC_V0.1(PCB)/      KiCad carrier project  [not started]
    SchematicPDF/                Exported schematics
(3)Firmware(Software)/           STM32CubeIDE C project  [not started]
(4)Drone_Build_ComponentsList.xlsx
(5)FullyAssemble/                Assembly notes, wiring, test logs
```

---

## 🎯 Why I'm building the controller instead of buying one

Off-the-shelf controllers like Matek, Pixhawk and SpeedyBee are cheap and they work well, so this isn't about saving money — buying one would be faster and cheaper. I want to own the whole stack end to end: schematic capture, PCB layout, sensor drivers, the fusion filter, the control loops. When I'm done I want a controller where every sensor reading and every motor output traces back to code I wrote and copper I laid out.

---

## ⚡ Safety

A 450 quad with 11-inch props on 4S isn't a toy, and I'm treating it that way.

- **Props off the motors for every bench test.** No exceptions.
- Power rails metered on a current-limited supply before the Nucleo ever goes into the carrier.
- LiPos charged and stored in a fire-safe bag.
- No armed testing until I have a failsafe path I've actually verified.
- First flights tethered or in open space, well clear of people.
- Flying within **CAA Part 101** here in New Zealand.

---

## 📜 Changelog

| Date | What I did |
|---|---|
| 2026-11-16 | **Architecture complete** — BMI323 IMU selected, power tree defined, CAN FD and SD logging added, full block diagram written up |
| 2026-11-15 | Added 33 issues across 9 milestones; wiki created |
| 2026-11-14 | Added ST reference docs and MB1137 Altium source; renamed `(3)Software` → `(3)Firmware(Software)` |
| 2026-11-12 | Created `Architecture.md` |
| 2026-11-10 | Rewrote the README with a full project description and status badges |
| 2026-11-08/09 | Placed the first 10 parts orders |

---

*Apache 2.0. This is an active personal project — nothing here has flown yet.*
