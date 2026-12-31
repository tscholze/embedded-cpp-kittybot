# KittyBot v0.2 – Wiring

🇩🇪 [Deutsche Version](wiring_De.md)

> [!WARNING]
> **Not tested on real hardware yet.** Build it on the table first and run the tests from the [firmware guide](firmware/README.md#bench-test).

![Wiring](wiring.svg)

The pins are set in [`config.h`](firmware/kittybot/config.h). The diagram is generated from it: `python3 tools/art/wiring.py`.

## Taking it apart again

Nothing valuable is wired in for good. The three perfboards hold only sockets, plugs and parts worth a few cents. No glue.

| Part | Connection | To remove it |
|---|---|---|
| ESP32, DRV8833 | in female headers on the main board | pull out |
| 74AHCT125 | in a 14-pin IC socket (2 × 7 round sockets) | pull out |
| Head board, back board | ribbon cable, plugged at both ends | unplug |
| Displays, HC-SR04, TTP223B, OLED | own cable: JST-XH at the board, Dupont socket at the module | unplug |
| SG90 | its own plug, uncut, on a 3-pin header | unplug |
| Motors | JST-XH on the main board, 2 solder joints on each motor | unplug, unsolder if needed |
| Battery shield, main switch | JST-XH on the main board, soldered to the shield and switch | unplug, unsolder if needed |
| LED stick, buttons | JST-XH on the back board, soldered to the part | unplug, unsolder if needed |

### Crimping the cables to the modules

The modules stay as they are, their pin headers fit into Dupont sockets. The board has JST-XH: the plug holds tight and fits only one way round.

1. Cut 0.14 mm² wire to length and strip about 2 mm.
2. Crimp the contact: the front tabs grip the bare copper, the rear tabs grip the insulation. Give it a short pull, it must hold.
3. Push all wires of one module into one shared housing until they click.
4. **At the module, go by the printed labels, not the position.** The pin order differs between manufacturers; on the OLED, VCC and GND are often swapped.
5. Check with a multimeter, mark pin 1 at the module and secure the cable with a cable tie. The Dupont end does not lock.

**OLED and buttons both have a 4-pin plug.** Label the plugs on the back board. The HC-SR04 and the battery use the same size too: the battery plug only goes to the main board.

**JST-XH has a 2.5 mm pitch, perfboard 2.54 mm.** Up to 8 pins it still fits, just insert the header straight.

Simple jumper wires are enough for the bench test.

**The SG90 plug has no key.** Brown is GND, red is 5 V, orange is the signal. Mark the brown side on the board.

## Power

| From | To | Note |
|---|---|---|
| Battery shield **5V** pin | **main switch** (≥ 3 A) → 5 V rail | not USB-A. Plug on the main board: JST-XH with 4 pins, 2 for 5 V and 2 for GND |
| Battery shield **GND** pin | GND of the main board | |
| 5 V rail | 1000 µF (or 2 × 470 µF in parallel) to GND | cushions the motors starting. Mind the polarity |
| 5 V rail | DRV8833 **VM**, SG90, 74AHCT125, head and back cable | |
| 5 V rail | **Schottky diode** (≥ 1 A, e.g. 1N5819) → ESP32 **5V** pin | stops USB from feeding the servo and motors. The ring marks the ESP32 side |
| ESP32 **3V3** pin | displays, OLED, TTP223B | about 150 mA in total |

The two AA cells are not enough: they only deliver 2.4–3 V, and the robot needs about 5 V at 0.9 A while driving.

**Open:** sources rate the battery shield anywhere from 1 A to 3 A. The bench test decides whether it stays.

## Head cable (16-pin ribbon, 2 × 8)

| Wire | Signal | GPIO | Goes to |
|---|---|---|---|
| 1 | 5V | – | HC-SR04 |
| 2 | GND | – | |
| 3 | 3V3 | – | displays, TTP223B |
| 4 | GND | – | |
| 5 | SCK | 12 | both displays |
| 6 | GND | – | |
| 7 | MOSI | 11 | both displays (often labelled SDA or DIN) |
| 8 | DC | 9 | both displays |
| 9 | CS L | 10 | left eye (the cat's left) |
| 10 | CS R | 13 | right eye |
| 11 | RST | 14 | both displays |
| 12 | BL | 21 | backlight, leave open if the module has no BL pin |
| 13 | TOUCH | 47 | TTP223B I/O |
| 14 | TRIG | 2 | HC-SR04 TRIG |
| 15 | GND | – | |
| 16 | ECHO | 42 | HC-SR04 ECHO, **through the divider** |

**ECHO needs a divider.** The HC-SR04 sends 5 V, the ESP32 tolerates 3.3 V. On the head board: ECHO → 1 kΩ → wire 16, and wire 16 → 2 kΩ → GND.

## Back cable (10-pin ribbon, 2 × 5)

| Wire | Signal | GPIO | Goes to |
|---|---|---|---|
| 1 | 5V | – | LED stick |
| 2 | GND | – | |
| 3 | 3V3 | – | OLED |
| 4 | GND | – | |
| 5 | SDA | 17 | OLED |
| 6 | SCL | 18 | OLED |
| 7 | LED | 8 | LED stick DIN |
| 8 | START | 39 | button to GND |
| 9 | MODE | 40 | button to GND |
| 10 | STOP | 41 | button to GND |

The LED signal first goes through the 74AHCT125 on the main board: GPIO 8 → 1A, 1Y → 330 Ω → wire 7. VCC to 5 V, 1OE to GND, and the inputs of the unused gates to GND.

## On the main board

| Part | Pin | GPIO | Note |
|---|---|---|---|
| DRV8833 | IN1 / IN2 | 4 / 5 | left motor on OUT1/OUT2 |
| DRV8833 | IN3 / IN4 | 6 / 7 | right motor on OUT3/OUT4 |
| DRV8833 | nSLEEP (EEP, SLP) | 15 | see below |
| SG90 | signal | 16 | red to 5 V, brown to GND |
| Battery voltage (optional) | – | 1 | 18650 + → 100 kΩ → GPIO 1 → 100 kΩ → GND, then set `BATTERY_ENABLED` |

**Check nSLEEP before connecting it:** some DRV8833 modules pull this pin up to the motor voltage through a solder jumper. Power the module alone and measure. If there is more than 3.3 V on it, open the jumper.

**Spare:** GPIO 38 or 48 (the on-board LED is on one of them). **Never use:** 0, 3, 45, 46 (boot), 19, 20 (USB), 26–37 (memory), 43, 44 (serial).

## Notes

- **Ribbon cables** plug onto plain pin headers that are **not keyed**. Only the printed collar (still to be designed) or a box header makes them fit one way round. The wrong way round puts 5 V on a pin of the ESP32. Mark wire 1 on the cable and the board. Check with a multimeter before plugging in: wire 1 is 5 V, wire 3 is 3.3 V.
- **Head cable as short as possible,** at most 15 cm. If the eyes show stripes, lower `EYE_SPI_HZ` to 27 MHz.
- **DRV8833:** 1.5 A continuous and 2 A peak per motor. The version in the "PW" package only takes 0.5 A continuously. The TT motors draw about 0.15 A idling and 1.1–1.5 A when blocked.
- **USB and battery at the same time** is only allowed with the diode. Without it, [pull the ESP32 out for flashing](README.md#not-at-roboter-bausatz). Either way, lift the wheels off the table while uploading.
