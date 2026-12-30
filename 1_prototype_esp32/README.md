# KittyBot 🐱 – Prototype 1 (v0.2): plan

🇩🇪 [Deutsche Version](README_De.md)

> [!NOTE]
> **In development.** Nothing here is ready to print or build yet. For a cat you can build today, use [prototype 0 (v0.1)](../0_prototype_arduino/README.md).

v0.2 is a **cyber cat**: white armour, a dark visor with two round displays as eyes, a glowing spine and a segmented tail. It still roams, dodges, blinks, wags and naps, and now it also likes being petted. It stays modular, but gets **far easier to screw together**. What v0.1 taught us is in [lessons_learned.md](lessons_learned.md).

## Hardware

| Function | Part |
|---|---|
| Brain | ESP32-S3-DevKitC-1 **N16R8** |
| Motors | 2 × TT motor with Ø 59.8 wheels, as in v0.1, on a **DRV8833** |
| Eyes | 2 × GC9A01, 1.28", round, 240 × 240 |
| Snout | HC-SR04 |
| Petting | TTP223B under the top of the head |
| Status | 0.96" OLED (SSD1306) on the back |
| Control | 3 buttons: start/pause, mode, stop. Plus a web page over the ESP32's Wi-Fi |
| Light | WS2812 stick with 8 LEDs as the spine |
| Tail | SG90 with 6–8 printed links |
| Power | AZDelivery 18650 Battery Shield V3 with one main switch |

Details: [wiring.md](wiring.md).

## Goals

1. **Easy to screw together.** M3 × 8 into heat-set inserts everywhere, except for the motors (M3 × 25) and the servo (M2). Every screw can be reached with a straight screwdriver: a free channel of Ø 8 mm, 100 mm long. At most 35 screws (M3, M4, M5).
2. **Tidy.** One main board and two keyed ribbon cables to the head and back instead of loose wires (E7, M11).
3. **One switch** turns off everything (E1).
4. **Fits the first time.** Modelled from measured parts, checked with a fit test (M1, M7, M8).
5. **Never drives blind.** Notices a missing sensor and being stuck (F1, F4).

6. **Remote control.** From a phone over Wi-Fi, without an app. If the connection drops, the cat stops.
7. **Comes apart again.** Everything valuable is plugged or screwed in and can be reused, nothing is glued. [What is connected how](wiring.md#taking-it-apart-again).

**Not in v0.2:** Bluetooth, an app of its own, a camera or sound.

## Decided

| Question | Decision | Why |
|---|---|---|
| Microcontroller | ESP32-S3, not C3 | 23 pins are needed, a C3 has about 13 usable ones |
| Motor driver | DRV8833 | 1.5 A per motor is enough, loses only 0.1–0.2 V. Fallback: TB6612FNG |
| Connections | perfboard with sockets, ribbon cables, plugs | breadboards are too big and work loose while driving. All modules can be unplugged |
| Power | 18650 shield, not 2 × AA | 2 AA only deliver 2.4–3 V |
| Tail | links on the SG90, with a piece of filament as the spring | moves like a wave without more electronics |
| Remote control | web page on the ESP32, only in the home network or the cat's own Wi-Fi | no app, no cloud, no extra parts |
| Look | white and dark grey with turquoise | |
| Rear support | keep the printed skid | the cat drives on smooth floors |

## Modules

1. **Frame** (dark): base plate with posts, motors, battery, skid, paws and tail
2. **Tray:** carries the main board, 4 screws from above. No metal around the ESP32's antenna
3. **Head:** white helmet, open at the front. The dark visor with displays and sensor is screwed on from the front
4. **Body:** white armour, hooked in at the front, 2 screws at the back
5. **Back plate** (dark): OLED, buttons and light, 4 screws from above. Also the service hatch
6. **Tail:** on the frame, so the body comes off without touching it

## Shopping list

Check what you already have:

- [ ] Perfboard 7 × 9 cm, plus 2 small ones (5 × 7 and 4 × 6 cm), e.g. this [set of 7](https://www.roboter-bausatz.de/p/7x-doppelseitige-lochrasterplatinen)
- [ ] Cables and connectors: see the table below
- [ ] 74AHCT125, Schottky diode ≥ 1 A, 1000 µF / 10 V
- [ ] Resistors: 330 Ω, 1 kΩ, 2 kΩ (optional 2 × 100 kΩ)
- [ ] Rocker switch ≥ 3 A, 3 push buttons

### Cables and connectors

Prices per piece without shipping, checked on 2026-12-26 and 2026-12-28. Quantities include a few spares.

| Qty | Part | For | Shop | Price |
|---|---|---|---|---|
| 1 | [Ribbon cable set, 16 pins](https://www.reichelt.com/de/en/shop/product/awg28_set_1m_cable_plugs_16-pol-208108) | head cable: 1 m cable, 2 box headers, 2 ribbon connectors | Reichelt | €7.10 |
| 1 | [Ribbon cable set, 10 pins](https://www.reichelt.com/de/en/shop/product/awg28_set_1m_cable_plugs_10-pol-208106) | back cable: same contents | Reichelt | €6.25 |
| 3 | [JST-XH header, 2 pins](https://www.reichelt.com/de/en/shop/product/jst_pin_header_straight_1x2-pin_xh-185073) | on the boards: motors | Reichelt | €0.17 |
| 3 | [JST-XH header, 3 pins](https://www.reichelt.com/de/en/shop/product/jst_pin_header_straight_1x3-pin_xh-185074) | on the boards: TTP223B, LED stick | Reichelt | €0.21 |
| 5 | [JST-XH header, 4 pins](https://www.reichelt.com/de/en/shop/product/jst_pin_header_straight_1x4-pin_xh-185075) | on the boards: battery, HC-SR04, OLED, buttons | Reichelt | €0.20 |
| 3 | [JST-XH header, 8 pins](https://www.reichelt.com/de/en/shop/product/jst_pin_header_straight_1x8-pin_xh-185078) | on the boards: 2 displays | Reichelt | €0.35 |
| 3 | [JST-XH housing, 2 pins](https://www.reichelt.com/de/en/shop/product/jst_socket_housing_1x2-pin_xh-185085) | counterpart on the cable | Reichelt | €0.05 |
| 3 | [JST-XH housing, 3 pins](https://www.reichelt.com/de/en/shop/product/jst_socket_housing_1x3-pin_xh-185086) | counterpart on the cable | Reichelt | €0.09 |
| 5 | [JST-XH housing, 4 pins](https://www.reichelt.com/de/en/shop/product/jst_socket_housing_1x4-pin_xh-185087) | counterpart on the cable | Reichelt | €0.07 |
| 3 | [JST-XH housing, 8 pins](https://www.reichelt.com/de/en/shop/product/jst_socket_housing_1x8-pin_xh-185090) | counterpart on the cable | Reichelt | €0.10 |
| 60 | [JST-XH crimp contact, AWG 28–22](https://www.reichelt.com/de/en/shop/product/jst_-_crimp_contact_socket_-_xh-405981) | 42 needed, the rest to practise | Reichelt | €0.04 |
| 1 | [Dupont crimp contact, female, pack of 100](https://www.berrybase.de/en/dupont-crimp-contact-for-cable-awg-22-28-female) | module end, 27 needed | BerryBase | €3.90 |
| 3 | [Dupont housing, 8 pins](https://www.berrybase.de/en/dupont-housing-1x8-pin) | module end: displays | BerryBase | €0.16 |
| 3 | [Dupont housing, 4 pins](https://www.berrybase.de/en/dupont-housing-1x4-pin) | module end: HC-SR04, OLED | BerryBase | €0.05 |
| 2 | [Dupont housing, 3 pins](https://www.berrybase.de/en/dupont-housing-1x3-pin) | module end: TTP223B | BerryBase | €0.04 |
| 1 | [Jumper wires, female to female, 40 × 10 cm](https://www.berrybase.de/en/40pin-jumper-dupont-cable-female-female-separable-019234a38fbc73d195bb2fec42ba2c3f) | only for the bench test | BerryBase | €1.60 |
| 1 | [Pin header, 40 pins](https://www.berrybase.de/en/male-connector-1x-40-pin-rm-2.54-straight) | break off 3 pins: SG90 | BerryBase | €0.60 |
| 1 | [IC socket, 14 pins](https://www.berrybase.de/en/ic-socket-14-pin-rm-2.54mm-tht) | 74AHCT125 | BerryBase | €0.96 |
| 3 | [Female header, 40 pins](https://www.roboter-bausatz.de/p/40-pin-2.54-mm-buchsenleiste-einreihig) | cut to 2 × 22 for the ESP32 and to size for the DRV8833 | Roboter-Bausatz | €0.65 |
| 1 | [Wire 22 AWG red, 10 m](https://www.roboter-bausatz.de/p/22awg-silikonkabel-10m-rolle-rot) | 5 V: battery, switch and main board, motors | Roboter-Bausatz | €3.45 |
| 1 | [Wire 22 AWG black, 10 m](https://www.roboter-bausatz.de/p/22awg-silikonkabel-10m-rolle-schwarz) | GND | Roboter-Bausatz | €3.45 |
| 1 | [Wire 0.14 mm², 10 colours, 10 m each](https://www.reichelt.com/de/en/shop/product/insulated_stranded_copper_wire_10_m_10x_0_14_mm_multicolored-410615) | signals on the boards and cables to the modules | Reichelt | €11.50 |
| 1 | [Optional: 10 ribbon connectors, 16 pins](https://www.roboter-bausatz.de/p/10-stueck-idc-buchse-16-polig-2x8p-2.54mm) | spares in case one breaks while pressing | Roboter-Bausatz | €1.09 |
| 1 | [Optional: 10 ribbon connectors, 10 pins](https://www.roboter-bausatz.de/p/10-stueck-idc-buchse-10-polig-2x5p-2.54mm) | spares | Roboter-Bausatz | €1.47 |

- **Ribbon cable:** cut it to length first (head at most 15 cm), then press the connectors on evenly in a vice. The red edge goes to wire 1.
- **Female headers:** cutting destroys one contact, so cut through the 23rd.
- **The battery has 4 pins on purpose:** two wires share the current, and the plug does not fit a motor header.
- **Crimping tool:** it must crimp open contacts of 0.08–0.5 mm², e.g. SN-28B or SN-01BM. Tools for ferrules or cable lugs do not fit.
- **Check every cable** with a multimeter before switching on for the first time, the battery cable first.
- **Displays:** count the pins first. With 7 pins (no BL), use the [7-pin Dupont housing](https://www.berrybase.de/en/dupont-housing-1x7-pin) at the module. The board keeps its 8-pin plug, with the BL pin left empty.

## Measure first

Please measure the real parts with calipers and note the values here.

- [ ] GC9A01: board (length × width × height), position of the display, holes: ______
- [ ] OLED: board, visible area, holes: ______
- [ ] LED stick: length × width × height, holes: ______
- [ ] TTP223B: board and sensor area: ______
- [ ] ESP32-S3: length × width, distance between the pin rows, position of the USB sockets: ______
- [ ] DRV8833: board, and is the pin labelled EEP or SLP: ______
- [ ] Main switch: cutout and depth. Buttons: size and height: ______
- [ ] Battery shield: hole spacing (v0.1 assumes 93 × 23 mm), board (99 × 29 mm), side of the USB-A socket: ______
- [ ] TT motor: shaft to mounting holes (assumed 20 mm), clip (assumed 1.6 mm): ______
- [ ] SG90: body, cable exit. Horn: hub Ø, arm width, length, thickness: ______

## Roadmap

- [x] Lessons learned, plan, wiring
- [x] Firmware for the ESP32-S3: compiles, not tested on hardware
- [x] Remote control over Wi-Fi: simulated on a computer, not tested on hardware
- [x] **1. Look:** 3D concept approved
- [ ] **2. Bench test and measuring:** [bench test](firmware/README.md#bench-test), list above
- [ ] **3. Fit test:** print a strip with all cutouts and two tail links
- [ ] **4. CAD:** every part, with collision and screwdriver checks
- [ ] **5. Test build:** print, assemble, drive
- [ ] **6. Finish:** STLs, plates, pictures, build guide (English + German)
- [ ] **7. Release:** version `0.2`, changelog, tag `v0.2`

## What's here

| Path | State |
|---|---|
| [`wiring.md`](wiring.md) | Wiring for v0.2, not tested yet |
| [`firmware/`](firmware/README.md) | Firmware for the ESP32-S3, reports itself as `0.2-dev` |
| [`lessons_learned.md`](lessons_learned.md) | What v0.1 taught us |
| [`tools/`](tools/README.md) | Scripts for wiring, plates, pictures, drawings and banners |
| `kittybot.sc` | Still the unchanged v0.1 design, only as a reference for dimensions. Will be replaced in step 4 |
