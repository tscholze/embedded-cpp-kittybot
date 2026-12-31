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
- [ ] JST-XH parts: see below
- [ ] Connectors, cables and small parts: see the table below
- [ ] 74AHCT125 and Schottky diode ≥ 1 A (e.g. 1N5819): [from another shop](#not-at-roboter-bausatz)
- [ ] Rocker switch ≥ 3 A, 3 push buttons

### Connectors, cables and small parts

All from Roboter-Bausatz, €38.64 in total. Prices per piece without shipping, checked on 2026-12-31.

| Qty | Part | For | Price |
|---|---|---|---|
| 1 | [Ribbon cable, 16 wires, 1 m](https://www.roboter-bausatz.de/p/1-meter-flachbandkabel-16-polig-1-27mm-grau) | head cable | €1.21 |
| 1 | [Ribbon cable, 10 wires, 1 m](https://www.roboter-bausatz.de/p/1-meter-flachbandkabel-10-polig-1-27mm-grau) | back cable | €0.85 |
| 1 | [10 ribbon connectors, 16 pins](https://www.roboter-bausatz.de/p/10-stueck-idc-buchse-16-polig-2x8p-2.54mm) | head cable, 2 needed | €1.09 |
| 1 | [10 ribbon connectors, 10 pins](https://www.roboter-bausatz.de/p/10-stueck-idc-buchse-10-polig-2x5p-2.54mm) | back cable, 2 needed | €1.25 |
| 2 | [Pin header, 40 pins](https://www.roboter-bausatz.de/p/40-pin-2-54-mm-stiftleiste-einreihig) | counterpart of the ribbon cables: 4 × 8 and 4 × 5 pins. Plus 3 pins for the SG90 | €0.45 |
| 3 | [Female header, 40 pins](https://www.roboter-bausatz.de/p/40-pin-2.54-mm-buchsenleiste-einreihig) | cut to 2 × 22 for the ESP32 and to size for the DRV8833 | €0.65 |
| 1 | [Header with round sockets, 40 pins](https://www.roboter-bausatz.de/p/40-pin-2-54-mm-stiftleiste-mit-rundkopf-sockel) | IC socket for the 74AHCT125: break off 2 × 7 pins | €0.89 |
| 1 | [Dupont set, 650 parts](https://www.roboter-bausatz.de/p/dupont-buchsen-stecker-crimp-kontakte-650-teile-set) | module end: 27 female contacts needed, housings with 2, 3, 4 and 6 pins | €6.55 |
| 1 | [Jumper wires, female to female, 40 × 10 cm](https://www.roboter-bausatz.de/p/40-pin-jumper-kabel-buchse-buchse-10-cm) | only for the bench test | €1.88 |
| 1 | [Wire 22 AWG red, 10 m](https://www.roboter-bausatz.de/p/22awg-silikonkabel-10m-rolle-rot) | 5 V: battery, switch and main board, motors | €3.45 |
| 1 | [Wire 22 AWG black, 10 m](https://www.roboter-bausatz.de/p/22awg-silikonkabel-10m-rolle-schwarz) | GND | €3.45 |
| 1 | [Wire 26 AWG yellow, 10 m](https://www.roboter-bausatz.de/p/26awg-silikonkabel-10m-rolle-gelb) | signals on the boards and cables to the modules | €2.59 |
| 1 | [Wire 26 AWG green, 10 m](https://www.roboter-bausatz.de/p/26awg-silikonkabel-10m-rolle-gruen) | signals | €2.59 |
| 1 | [Wire 26 AWG blue, 10 m](https://www.roboter-bausatz.de/p/26awg-silikonkabel-10m-rolle-blau) | signals | €2.59 |
| 1 | [Wire 26 AWG white, 10 m](https://www.roboter-bausatz.de/p/26awg-silikonkabel-10m-rolle-weiss) | signals | €2.59 |
| 1 | [20 electrolytic capacitors, 470 µF / 63 V](https://www.roboter-bausatz.de/p/20x-elko-elektrolytkondensator-63v-470uf-13x21mm-radial) | 2 in parallel instead of 1000 µF | €4.24 |
| 1 | [Resistor 330 Ω](https://www.roboter-bausatz.de/p/metallschicht-widerstand-1-1-4w-330o) | LED signal | €0.19 |
| 1 | [Resistor 1 kΩ](https://www.roboter-bausatz.de/p/metallschicht-widerstand-1-1-4w-1k) | voltage divider for ECHO | €0.19 |
| 1 | [Resistor 2 kΩ](https://www.roboter-bausatz.de/p/metallschicht-widerstand-1-1-4w-2k) | voltage divider for ECHO | €0.19 |

### JST-XH parts

For the boards (headers) and the cables (housings), including a few spares:

| Pins | Headers | Housings | For |
|---|---|---|---|
| 2 | 3 | 3 | motors |
| 3 | 3 | 3 | TTP223B, LED stick |
| 4 | 5 | 5 | battery, HC-SR04, OLED, buttons |
| 8 | 3 | 3 | 2 displays |

Plus 60 crimp contacts, 42 of them are needed. Many assortments stop at 5 pins. In that case, use one 5-pin and one 3-pin plug per display and label them, because the TTP223B and the LED stick have 3 pins too.

### Not at Roboter-Bausatz

Reichelt, for example, has both parts. The bench test works without them:

- **Schottky diode:** without it, USB also feeds the servo and motors. Connect the 5 V rail straight to the ESP32 and **pull the ESP32 out of its sockets for flashing.** Never connect USB and battery at the same time.
- **74AHCT125:** without it, GPIO 8 goes through 330 Ω straight to the LED stick. That often works but is outside the specification. Fit it in the finished robot.

### Notes

- **Ribbon cable:** cut it to length first (head at most 15 cm), then press the connectors on evenly in a vice. The marked edge goes to wire 1.
- **Pin headers instead of box headers:** solder two rows right next to each other, 2 × 8 for the head and 2 × 5 for the back. **They are not keyed:** plugged in the wrong way round, 5 V reaches a pin of the ESP32 and can destroy it. That is why each one gets a printed collar with a slot for the connector's key (still to be designed). Until then, mark wire 1 on the cable and the board.
- **Female headers:** cutting destroys one contact, so cut through the 23rd.
- **The battery has 4 pins on purpose:** two wires share the current, and the plug does not fit a motor header.
- **Crimping tool:** it must crimp open contacts of 0.08–0.5 mm², e.g. SN-28B or SN-01BM. Tools for ferrules or cable lugs do not fit.
- **Check every cable** with a multimeter before switching on for the first time, the battery cable first.
- **Displays:** the Dupont set has no 8-pin housing. Use a 6-pin and a 2-pin one side by side at the module. Count the pins first: with 7 pins (no BL), use 6 + 1 and leave the BL pin on the board empty.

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
