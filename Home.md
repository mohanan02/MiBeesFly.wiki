Welcome to the MiBeesFly wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>MiBeesFly 🐝 — Project Wiki</h1>
<p><a href="https://img.shields.io/badge/STATUS-WORK%20IN%20PROGRESS-E60026?style=plastic&amp;labelColor=0D0D0D&amp;logo=github&amp;logoColor=white">Status</a>
<a href="https://img.shields.io/badge/PHASE-HARDWARE%20DESIGN-1E90FF?style=plastic&amp;labelColor=0D0D0D">Phase</a>
<a href="https://img.shields.io/badge/MCU-STM32F767ZI-03234B?style=plastic&amp;labelColor=0D0D0D&amp;logo=stmicroelectronics&amp;logoColor=white">MCU</a>
<a href="https://img.shields.io/badge/EDA-KiCad-314CB0?style=plastic&amp;labelColor=0D0D0D&amp;logo=kicad&amp;logoColor=white">EDA</a>
<a href="https://img.shields.io/badge/Firmware-C%20%7C%20STM32CubeIDE-00599C?style=plastic&amp;labelColor=0D0D0D&amp;logo=c&amp;logoColor=white">Firmware</a></p>
<p><strong>I'm building a flight controller from scratch.</strong> A carrier module I'm designing in KiCad, built around an STM32 Nucleo-F767ZI, running C firmware I'm writing in STM32CubeIDE, flying a 450-class quadcopter. The plan is to fuse GPS, compass, optical flow, lidar and barometer so it holds position without drifting — indoors and out.</p>
<p><em>Last updated: 14 November 2026</em></p>
<hr>
<h2>📊 Where I'm at right now</h2>
<p><strong>Short version: I've bought the parts, I've picked my compute platform, and I'm about to start the custom hardware design.</strong> I haven't drawn a schematic yet and I haven't written any firmware. The project is about two weeks old.</p>
<pre><code>Overall progress   ███░░░░░░░░░░░░░░░░░   ~15%
</code></pre>

# | Phase | Progress | Where I'm at
-- | -- | -- | --
0 | Research & parts procurement | █████████░ 90% | 10 orders placed, NZ$838 spent
1 | Platform & architecture definition | ████░░░░░░ 40% | Nucleo picked; IMU still open
2 | Carrier schematic (KiCad) | ░░░░░░░░░░ 0% | What I'm starting next
3 | PCB layout & fabrication | ░░░░░░░░░░ 0% | Not started
4 | Board bring-up | ░░░░░░░░░░ 0% | Not started
5 | Sensor drivers (C / CubeIDE) | ░░░░░░░░░░ 0% | Not started
6 | Attitude estimation & stabilised flight | ░░░░░░░░░░ 0% | Not started
7 | Sensor fusion & position hold | ░░░░░░░░░░ 0% | Not started
8 | Failsafe, assembly & first flight | ░░░░░░░░░░ 0% | Not started


<hr>
<p><em>Apache 2.0. This is an active personal project — nothing here has flown yet.</em></p></body></html><!--EndFragment-->
</body>
</html># MiBeesFly 🐝 — Project Wiki

![[Status](https://img.shields.io/badge/STATUS-WORK%20IN%20PROGRESS-E60026?style=plastic&labelColor=0D0D0D&logo=github&logoColor=white)](https://img.shields.io/badge/STATUS-WORK%20IN%20PROGRESS-E60026?style=plastic&labelColor=0D0D0D&logo=github&logoColor=white)
![[Phase](https://img.shields.io/badge/PHASE-HARDWARE%20DESIGN-1E90FF?style=plastic&labelColor=0D0D0D)](https://img.shields.io/badge/PHASE-HARDWARE%20DESIGN-1E90FF?style=plastic&labelColor=0D0D0D)
![[MCU](https://img.shields.io/badge/MCU-STM32F767ZI-03234B?style=plastic&labelColor=0D0D0D&logo=stmicroelectronics&logoColor=white)](https://img.shields.io/badge/MCU-STM32F767ZI-03234B?style=plastic&labelColor=0D0D0D&logo=stmicroelectronics&logoColor=white)
![[EDA](https://img.shields.io/badge/EDA-KiCad-314CB0?style=plastic&labelColor=0D0D0D&logo=kicad&logoColor=white)](https://img.shields.io/badge/EDA-KiCad-314CB0?style=plastic&labelColor=0D0D0D&logo=kicad&logoColor=white)
![[Firmware](https://img.shields.io/badge/Firmware-C%20%7C%20STM32CubeIDE-00599C?style=plastic&labelColor=0D0D0D&logo=c&logoColor=white)](https://img.shields.io/badge/Firmware-C%20%7C%20STM32CubeIDE-00599C?style=plastic&labelColor=0D0D0D&logo=c&logoColor=white)

**I'm building a flight controller from scratch.** A carrier module I'm designing in KiCad, built around an STM32 Nucleo-F767ZI, running C firmware I'm writing in STM32CubeIDE, flying a 450-class quadcopter. The plan is to fuse GPS, compass, optical flow, lidar and barometer so it holds position without drifting — indoors and out.

*Last updated: 14 November 2026*

---

## 📊 Where I'm at right now

**Short version: I've bought the parts, I've picked my compute platform, and I'm about to start the custom hardware design.** I haven't drawn a schematic yet and I haven't written any firmware. The project is about two weeks old.

```
Overall progress   ███░░░░░░░░░░░░░░░░░   ~15%
```

| # | Phase | Progress | Where I'm at |
|---|---|---|---|
| 0 | Research & parts procurement | `█████████░` 90% | 10 orders placed, NZ$838 spent |
| 1 | Platform & architecture definition | `████░░░░░░` 40% | Nucleo picked; IMU still open |
| 2 | Carrier schematic (KiCad) | `░░░░░░░░░░` 0% | **What I'm starting next** |
| 3 | PCB layout & fabrication | `░░░░░░░░░░` 0% | Not started |
| 4 | Board bring-up | `░░░░░░░░░░` 0% | Not started |
| 5 | Sensor drivers (C / CubeIDE) | `░░░░░░░░░░` 0% | Not started |
| 6 | Attitude estimation & stabilised flight | `░░░░░░░░░░` 0% | Not started |
| 7 | Sensor fusion & position hold | `░░░░░░░░░░` 0% | Not started |
| 8 | Failsafe, assembly & first flight | `░░░░░░░░░░` 0% | Not started |

---

## ✅ What I've done so far

**I've bought nearly everything for the airframe.**
Ten orders placed on 8–9 November, NZ$838.46 including shipping. Frame, motors, ESCs, battery, radio, GNSS, optical flow and the discrete sensors are all paid for and either in transit or waiting on delivery.

**I've chosen my compute platform — the NUCLEO-F767ZI.**
This is the biggest decision I've made so far. I went with the STM32F767ZIT6 because it's a Cortex-M7 with a **double-precision FPU** — my fusion filter and control loops are going to be floating-point heavy, and having hardware double precision saves me from a whole class of numerical problems I'd hit on an M4. The Nucleo-144 form factor also brings out nearly every pin on the ST Morpho headers, which is what makes my carrier-board approach possible in the first place.

**I've gathered the reference documentation.**
I've committed ST's reference material for the board under `(1)HIghLevelDesign&(NOTES)/STMN32UCLEOBOARD/`:

| File | Why I pulled it |
|---|---|
| `DB_nucleo-f767zi.pdf` | Nucleo-144 family data brief (DB3171) — confirms NUCLEO-F767ZI → STM32F767ZIT6, board ID MB1137, on-board ST-LINK/V2-1 |
| `um1974-stm32-nucleo144-boards-mb1137-*.pdf` | **The one I'll actually live in.** Connector pinouts, solder-bridge config, power-supply modes |
| `NUCLEO-144pins_Altium_Schematics-Layout/` | ST's official MB1137 source schematics and PCB (Altium) |
| `tn1235-overview-of-stlink-derivatives-*.pdf` | ST-LINK variant reference |
| `stm32_eval-tools_portfolio.pdf` | ST evaluation tooling overview |

**I've tidied up the repository.**
Renamed `(3)Software` to `(3)Firmware(Software)`, added a `.gitignore` covering Office lock files, KiCad backups and CubeIDE build output, and created `Architecture.md` as a placeholder.

---

## 🚧 What I'm working on

| Item | Where it's at |
|---|---|
| `Architecture.md` | Created but **still empty** — I haven't written the design down yet |
| Flight controller | Designing it — this is the whole point of the project |
| Power distribution board | Designing it; I may fold it into the carrier board |
| Carrier schematic | Reference material gathered, nothing drawn yet |

---

## ⚠️ Decisions I still need to make

These are blocking me — I can't finish the schematic until I've settled them. Roughly in order of how much they're in my way.

### 1. I haven't picked an IMU 🔴 **critical**
I have **no gyroscope or accelerometer in my parts list**, and the Nucleo doesn't have one on board. Nothing flies without this. It also blocks the schematic rather than just the build: whichever part I choose decides my bus (I want SPI, not I²C, to get the sample rates I need), the interrupt pin routing, and how I isolate it mechanically on the PCB. I'm looking at the ICM-42688-P, BMI270 and the MPU-6000 family.

### 2. How my carrier mates to the Nucleo 🟠
Do I mate to the **ST Morpho** headers for full pin access but a bulkier board, or the **Zio/Arduino** headers for fewer pins and a more standard footprint? UM1974 has the pinout tables I need to decide. This sets my board outline and my entire connector layout.

### 3. Propellers 🟠
The 1147 (11-inch) carbon props I ordered are too big for a 450 frame and will likely push my SunnySky X2216s past their ~20 A limit on 4S. **I should be running 1047 (10×4.7).** I also need prop adapters — the X2216 has a flat shaft. I flagged this when I built the parts list and still haven't fixed it.

### 4. Power architecture 🟡
How I power the Nucleo in flight (ESC UBEC → E5V/VIN), what rails my carrier generates (3V3 for sensors, 5V for peripherals), and whether I put battery voltage and current sensing on the carrier or keep a separate PDB.

### 5. Altium vs KiCad 🟡
ST's reference design is in **Altium** and I'm working in **KiCad**. I can't open those files directly, so I'm treating them as a visual reference for pinouts and connector geometry rather than something I can import. `MB1137.pdf` is the version I can actually use.

---

## 🗺️ My roadmap

### Phase 1 — Architecture definition *(where I am now)*
- [ ] Pick the IMU and write down why
- [ ] Decide Morpho vs Zio
- [ ] Draw my power tree (battery → ESC UBEC → Nucleo → carrier rails)
- [ ] Allocate buses and pins: IMU on SPI, baro/mag on I²C, GPS on UART, receiver on UART (ELRS/CRSF), 4× motor PWM/DShot on timer outputs
- [ ] Get all of it into `Architecture.md`

### Phase 2 — Carrier schematic (KiCad)
- [ ] Set up my KiCad project under `(2)Hardware/MiBeesFly_FC_V0.1(PCB)/`
- [ ] Nucleo header footprints and net assignment
- [ ] Power regulation and protection
- [ ] Sensor sub-circuits — IMU, BMP390, MMC5983MA
- [ ] Connectors: GPS, flow/lidar, ESC signal, receiver, telemetry
- [ ] Export the schematic PDF to `(2)Hardware/SchematicPDF/`

### Phase 3 — PCB layout & fabrication
- [ ] Board outline and mechanical fit to the 450 frame
- [ ] Placement — IMU near the centre of mass, magnetometer away from current paths
- [ ] Routing, ground plane strategy, power pour
- [ ] DRC, fab outputs, order V0.1

### Phase 4 — Bring-up
- [ ] Check my power rails before I ever plug the Nucleo in
- [ ] ST-LINK connection and blinky
- [ ] One sensor driver at a time, each verified against readings I trust

### Phase 5 — Flight software
- [ ] Sensor drivers: IMU, baro, mag, GNSS, optical flow + lidar
- [ ] Attitude estimation — complementary filter first, then an EKF
- [ ] Rate loop → angle loop → stabilised flight
- [ ] Motor mixing and ESC protocol
- [ ] Receiver input and arming logic

### Phase 6 — Fusion & autonomy
- [ ] Altitude hold (baro + lidar + accel)
- [ ] Outdoor position hold (GNSS)
- [ ] Indoor position hold (optical flow)
- [ ] **Clean handover between GNSS and flow** — the hardest part, and the reason I'm building this
- [ ] Failsafe and telemetry

### Phase 7 — Integration
- [ ] Full assembly, vibration isolation, wiring
- [ ] Bench tests with props off
- [ ] Tethered hover
- [ ] First free flight ✈️

---

## 🔧 My hardware

### Compute
| | |
|---|---|
| Board | NUCLEO-F767ZI (Nucleo-144, ST board ID MB1137) |
| MCU | STM32F767ZIT6, Arm Cortex-M7 with double-precision FPU |
| Debugger | On-board ST-LINK/V2-1 — no external probe needed |
| User manual | UM1974 |

### Sensors
| Sensor | Part | What it does for me | Status |
|---|---|---|---|
| IMU | **TBD** | Gyro + accel — the core of my attitude estimation | 🔴 **not picked yet** |
| GNSS + compass | Beitian BE-882i (M10 + IST8310) | Outdoor position and heading | Ordered |
| Optical flow + lidar | Matek 3901-L0X | Indoor velocity and low-altitude range | Ordered |
| Magnetometer | MMC5983MA ×2 | On-board heading reference | Awaiting delivery |
| Barometer | BMP390 ×2 | Altitude hold | Awaiting delivery |

> **Note to self:** I originally marked the MMC5983MA and BMP390 as *"possibly redundant"* in my parts list. That was true if I'd bought a commercial flight controller — they'd have been built in. Since I'm building my own carrier, they're **required**.

### Airframe & power
| | |
|---|---|
| Frame | Happy 450 (4-axle), ~10 in max prop |
| Motors | SunnySky X2216 880 KV ×4 |
| ESCs | 40 A, 2–4S, 5 V 3 A UBEC ×4 (+1 spare) |
| Battery | 4S 5200 mAh 120C LiPo, XT60 (~376 g) |
| Radio | RadioMaster Pocket (ELRS) + XR1 receiver |
| Props | ⚠️ I ordered 1147 — should be 1047 |

---

## 💰 What I've spent

| | NZ$ |
|---|---|
| Parts ordered (10 orders, incl. shipping & fees) | **838.46** |
| Items subtotal | 644.46 |
| Shipping and fees | 194.00 |
| Still to buy | TBD |

**Already had:** 18650 cells for the transmitter.

**Still need to buy:** 1047 props and adapters, FPV camera, VTX and antenna, goggles or a phone receiver, a LiPo balance charger, and assembly bits (battery strap, XT60 connectors, GPS mast, vibration dampers, LiPo bag, wire, heat shrink).

Everything's tracked in `(4)Drone_Build_ComponentsList.xlsx`.

---

## 📁 How I've laid out the repo

```
(1)HIghLevelDesign&(NOTES)/
    Architecture.md              High-level design  [empty — need to write]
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

A 450 quad with 10-inch props on 4S isn't a toy, and I'm treating it that way.

- **Props off the motors for every bench test.** No exceptions.
- LiPos charged and stored in a fire-safe bag.
- No armed testing until I have a failsafe path I've actually verified.
- First flights tethered or in open space, well clear of people.
- Flying within **CAA Part 101** here in New Zealand.

---

## 📜 Changelog

| Date | What I did |
|---|---|
| 2026-11-14 | Added ST reference docs and the MB1137 Altium source; renamed `(3)Software` → `(3)Firmware(Software)` |
| 2026-11-12 | Created `Architecture.md` |
| 2026-11-11 | Extended `.gitignore` |
| 2026-11-10 | Rewrote the README with a full project description and status badges |
| 2026-11-08/09 | Placed 10 parts orders — frame, motors, ESCs, battery, radio, GNSS, flow/lidar, sensors |

---

*Apache 2.0. This is an active personal project — nothing here has flown yet.*
