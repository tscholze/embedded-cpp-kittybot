# KittyBot 🐱 – Prototyp 1 (v0.2): Plan

🇬🇧 [English version](README.md)

> [!NOTE]
> **In Entwicklung.** Hier ist noch nichts druck- oder baufertig. Eine Katze, die du heute bauen kannst, findest du bei [Prototyp 0 (v0.1)](../0_prototype_arduino/README_De.md).

v0.2 wird eine **Cyber-Katze**: weiße Panzerung, ein dunkles Visier mit zwei runden Displays als Augen, ein leuchtendes Rückgrat und ein Gliederschwanz. Sie streunt, weicht aus, blinzelt, wedelt und schläft wie bisher, und jetzt mag sie es auch, gestreichelt zu werden. Sie bleibt modular, lässt sich aber **viel leichter verschrauben**. Was wir aus v0.1 gelernt haben, steht in [lessons_learned_De.md](lessons_learned_De.md).

## Hardware

| Funktion | Bauteil |
|---|---|
| Gehirn | ESP32-S3-DevKitC-1 **N16R8** |
| Motoren | 2 × TT-Motor mit Ø-59,8-Rädern wie in v0.1, an einem **DRV8833** |
| Augen | 2 × GC9A01, 1,28", rund, 240 × 240 |
| Schnauze | HC-SR04 |
| Streicheln | TTP223B unter der Kopfoberseite |
| Status | OLED 0,96" (SSD1306) auf dem Rücken |
| Bedienung | 3 Knöpfe: Start/Pause, Modus, Stopp. Dazu eine Webseite über das WLAN des ESP32 |
| Licht | WS2812-Stick mit 8 LEDs als Rückgrat |
| Schwanz | SG90 mit 6–8 gedruckten Gliedern |
| Strom | AZDelivery 18650 Battery Shield V3 mit einem Hauptschalter |

Details: [wiring_De.md](wiring_De.md).

## Ziele

1. **Leicht zu verschrauben.** Überall M3 × 8 in Einschmelzmuttern, außer bei den Motoren (M3 × 25) und dem Servo (M2). Jede Schraube ist mit einem geraden Schraubendreher erreichbar: freier Kanal Ø 8 mm, 100 mm lang. Höchstens 35 Schrauben (M3, M4, M5).
2. **Aufgeräumt.** Ein Mainboard und zwei verpolsichere Flachbandkabel zu Kopf und Rücken statt loser Adern (E7, M11).
3. **Ein Schalter** schaltet alles aus (E1).
4. **Passt beim ersten Mal.** Nach gemessenen Teilen konstruiert, mit Passtest geprüft (M1, M7, M8).
5. **Fährt nie blind.** Merkt, wenn der Sensor fehlt oder sie festhängt (F1, F4).

6. **Fernsteuerbar.** Per Handy im WLAN, ohne App. Reißt die Verbindung ab, bleibt sie stehen.
7. **Wieder zerlegbar.** Alles Wertvolle ist gesteckt oder geschraubt und lässt sich weiterverwenden, geklebt wird nichts. [Was wie verbunden ist](wiring_De.md#wieder-zerlegbar).

**Nicht in v0.2:** Bluetooth, eigene App, Kamera oder Sound.

## Entschieden

| Frage | Entscheidung | Warum |
|---|---|---|
| Mikrocontroller | ESP32-S3, kein C3 | 23 Pins werden gebraucht, ein C3 hat rund 13 nutzbare |
| Motortreiber | DRV8833 | 1,5 A pro Motor reichen, verliert nur 0,1–0,2 V. Ersatz: TB6612FNG |
| Verbindungen | Lochraster mit Buchsenleisten, Flachbandkabel, Stecker | Breadboards sind zu groß und wackeln sich beim Fahren los. Alle Module lassen sich abziehen |
| Strom | 18650-Shield, nicht 2 × AA | 2 AA liefern nur 2,4–3 V |
| Schwanz | Glieder am SG90, mit einem Stück Filament als Feder | bewegt sich wie eine Welle, ohne weitere Elektronik |
| Fernsteuerung | Webseite auf dem ESP32, nur im Heimnetz oder im eigenen WLAN der Katze | keine App, keine Cloud, keine weiteren Teile |
| Look | Weiß und Dunkelgrau mit Türkis | |
| Auflage hinten | gedruckte Kufe behalten | die Katze fährt auf glattem Boden |

## Module

1. **Rahmen** (dunkel): Bodenplatte mit Pfosten, Motoren, Akku, Kufe, Pfoten und Schwanz
2. **Technikträger:** trägt das Mainboard, 4 Schrauben von oben. Um die Antenne des ESP32 kein Metall
3. **Kopf:** weißer Helm, vorne offen. Das dunkle Visier mit Displays und Sensor wird von vorne aufgeschraubt
4. **Rumpf:** weiße Panzerung, vorne eingehängt, hinten 2 Schrauben
5. **Rückenplatte** (dunkel): OLED, Knöpfe und Licht, 4 Schrauben von oben. Zugleich die Wartungsklappe
6. **Schwanz:** am Rahmen, damit der Rumpf abgeht, ohne ihn anzufassen

## Einkaufsliste

Schau, was du schon hast:

- [ ] Lochrasterplatine 7 × 9 cm, dazu 2 kleine (5 × 7 und 4 × 6 cm), z. B. dieses [7er-Set](https://www.roboter-bausatz.de/p/7x-doppelseitige-lochrasterplatinen)
- [ ] JST-XH-Teile: siehe unten
- [ ] Stecker, Kabel und Kleinteile: siehe Tabelle unten
- [ ] 74AHCT125 und Schottky-Diode ≥ 1 A (z. B. 1N5819): [aus einem anderen Shop](#nicht-bei-roboter-bausatz)
- [ ] Wippschalter ≥ 3 A, 3 Taster

### Stecker, Kabel und Kleinteile

Alles von Roboter-Bausatz, zusammen 38,64 €. Einzelpreise ohne Versand, Stand 31.12.2026.

| Menge | Teil | Wofür | Preis |
|---|---|---|---|
| 1 | [Flachbandkabel, 16-polig, 1 m](https://www.roboter-bausatz.de/p/1-meter-flachbandkabel-16-polig-1-27mm-grau) | Kopfkabel | 1,21 € |
| 1 | [Flachbandkabel, 10-polig, 1 m](https://www.roboter-bausatz.de/p/1-meter-flachbandkabel-10-polig-1-27mm-grau) | Rückenkabel | 0,85 € |
| 1 | [10 Pfostenbuchsen, 16-polig](https://www.roboter-bausatz.de/p/10-stueck-idc-buchse-16-polig-2x8p-2.54mm) | Kopfkabel, 2 nötig | 1,09 € |
| 1 | [10 Pfostenbuchsen, 10-polig](https://www.roboter-bausatz.de/p/10-stueck-idc-buchse-10-polig-2x5p-2.54mm) | Rückenkabel, 2 nötig | 1,25 € |
| 2 | [Stiftleiste, 40-polig](https://www.roboter-bausatz.de/p/40-pin-2-54-mm-stiftleiste-einreihig) | Gegenstück der Flachbandkabel: 4 × 8 und 4 × 5 Pins. Dazu 3 Pins für den SG90 | 0,45 € |
| 3 | [Buchsenleiste, 40-polig](https://www.roboter-bausatz.de/p/40-pin-2.54-mm-buchsenleiste-einreihig) | zuschneiden: 2 × 22 für den ESP32, passend für den DRV8833 | 0,65 € |
| 1 | [Leiste mit Rundkopf-Sockeln, 40-polig](https://www.roboter-bausatz.de/p/40-pin-2-54-mm-stiftleiste-mit-rundkopf-sockel) | IC-Sockel für den 74AHCT125: 2 × 7 Pins abtrennen | 0,89 € |
| 1 | [Dupont-Set, 650 Teile](https://www.roboter-bausatz.de/p/dupont-buchsen-stecker-crimp-kontakte-650-teile-set) | Modulseite: 27 Buchsenkontakte nötig, Gehäuse mit 2, 3, 4 und 6 Polen | 6,55 € |
| 1 | [Jumper-Kabel Buchse auf Buchse, 40 × 10 cm](https://www.roboter-bausatz.de/p/40-pin-jumper-kabel-buchse-buchse-10-cm) | nur für den Tischtest | 1,88 € |
| 1 | [Litze 22 AWG rot, 10 m](https://www.roboter-bausatz.de/p/22awg-silikonkabel-10m-rolle-rot) | 5 V: Akku, Schalter und Mainboard, Motoren | 3,45 € |
| 1 | [Litze 22 AWG schwarz, 10 m](https://www.roboter-bausatz.de/p/22awg-silikonkabel-10m-rolle-schwarz) | GND | 3,45 € |
| 1 | [Litze 26 AWG gelb, 10 m](https://www.roboter-bausatz.de/p/26awg-silikonkabel-10m-rolle-gelb) | Signale auf den Platinen und Kabel zu den Modulen | 2,59 € |
| 1 | [Litze 26 AWG grün, 10 m](https://www.roboter-bausatz.de/p/26awg-silikonkabel-10m-rolle-gruen) | Signale | 2,59 € |
| 1 | [Litze 26 AWG blau, 10 m](https://www.roboter-bausatz.de/p/26awg-silikonkabel-10m-rolle-blau) | Signale | 2,59 € |
| 1 | [Litze 26 AWG weiß, 10 m](https://www.roboter-bausatz.de/p/26awg-silikonkabel-10m-rolle-weiss) | Signale | 2,59 € |
| 1 | [20 Elkos, 470 µF / 63 V](https://www.roboter-bausatz.de/p/20x-elko-elektrolytkondensator-63v-470uf-13x21mm-radial) | 2 Stück parallel statt 1000 µF | 4,24 € |
| 1 | [Widerstand 330 Ω](https://www.roboter-bausatz.de/p/metallschicht-widerstand-1-1-4w-330o) | LED-Signal | 0,19 € |
| 1 | [Widerstand 1 kΩ](https://www.roboter-bausatz.de/p/metallschicht-widerstand-1-1-4w-1k) | Spannungsteiler für ECHO | 0,19 € |
| 1 | [Widerstand 2 kΩ](https://www.roboter-bausatz.de/p/metallschicht-widerstand-1-1-4w-2k) | Spannungsteiler für ECHO | 0,19 € |

### JST-XH-Teile

Für die Platinen (Stiftleisten) und die Kabel (Buchsengehäuse), mit etwas Reserve:

| Pole | Stiftleisten | Gehäuse | Wofür |
|---|---|---|---|
| 2 | 3 | 3 | Motoren |
| 3 | 3 | 3 | TTP223B, LED-Stick |
| 4 | 5 | 5 | Akku, HC-SR04, OLED, Knöpfe |
| 8 | 3 | 3 | 2 Displays |

Dazu 60 Crimpkontakte, 42 davon sind nötig. Viele Sortimente enden bei 5 Polen. Dann nimm pro Display einen 5- und einen 3-poligen Stecker und beschrifte sie, denn 3-polig sind auch TTP223B und LED-Stick.

### Nicht bei Roboter-Bausatz

Beide Teile gibt es z. B. bei Reichelt. Der Tischtest geht auch ohne sie:

- **Schottky-Diode:** Ohne sie versorgt USB auch Servo und Motoren. Verbinde die 5-V-Schiene dann direkt mit dem ESP32 und **zieh den ESP32 zum Flashen aus der Buchsenleiste.** Nie USB und Akku gleichzeitig anschließen.
- **74AHCT125:** Ohne ihn geht GPIO 8 über 330 Ω direkt an den LED-Stick. Das klappt oft, liegt aber außerhalb der Spezifikation. Für den fertigen Roboter einbauen.

### Hinweise

- **Flachbandkabel:** erst auf Länge schneiden (Kopf höchstens 15 cm), dann die Pfostenbuchsen im Schraubstock gleichmäßig aufpressen. Die markierte Kante kommt an Ader 1.
- **Stiftleisten statt Wannenstecker:** Löte je zwei Reihen direkt nebeneinander, 2 × 8 für den Kopf und 2 × 5 für den Rücken. **Sie haben keinen Verpolschutz:** Falsch herum gesteckt liegen 5 V an einem Pin des ESP32, das kann ihn zerstören. Darum bekommt jede einen gedruckten Kragen mit Aussparung für die Nase der Buchse (noch zu konstruieren). Bis dahin Ader 1 an Kabel und Platine markieren.
- **Buchsenleisten:** Beim Schneiden geht ein Kontakt verloren, also durch den 23. schneiden.
- **Der Akku ist absichtlich 4-polig:** Zwei Adern teilen sich den Strom, und der Stecker passt nicht in einen Motoranschluss.
- **Crimpzange:** Sie muss offene Kontakte mit 0,08–0,5 mm² crimpen können, z. B. SN-28B oder SN-01BM. Zangen für Aderendhülsen oder Kabelschuhe passen nicht.
- **Jedes Kabel** vor dem ersten Einschalten mit dem Multimeter durchmessen, zuerst das zum Akku.
- **Displays:** Das Dupont-Set hat kein 8-poliges Gehäuse. Nimm am Modul ein 6- und ein 2-poliges nebeneinander. Zähl vorher die Pins: Bei 7 Pins (ohne BL) nimm 6 + 1, der BL-Pin an der Platine bleibt frei.

## Zuerst messen

Bitte miss die echten Teile mit dem Messschieber und trag die Werte hier ein.

- [ ] GC9A01: Platine (Länge × Breite × Höhe), Lage des Displays, Löcher: ______
- [ ] OLED: Platine, sichtbare Fläche, Löcher: ______
- [ ] LED-Stick: Länge × Breite × Höhe, Löcher: ______
- [ ] TTP223B: Platine und Sensorfläche: ______
- [ ] ESP32-S3: Länge × Breite, Abstand der Pinreihen, Lage der USB-Buchsen: ______
- [ ] DRV8833: Platine, und heißt der Pin EEP oder SLP: ______
- [ ] Hauptschalter: Ausschnitt und Tiefe. Taster: Größe und Höhe: ______
- [ ] Akku-Shield: Lochabstand (v0.1 nimmt 93 × 23 mm an), Platine (99 × 29 mm), Seite der USB-A-Buchse: ______
- [ ] TT-Motor: Welle bis Befestigungslöcher (angenommen 20 mm), Klammer (angenommen 1,6 mm): ______
- [ ] SG90: Gehäuse, Kabelausgang. Horn: Naben-Ø, Armbreite, Länge, Dicke: ______

## Fahrplan

- [x] Lessons Learned, Plan, Verdrahtung
- [x] Firmware für den ESP32-S3: kompiliert, nicht an Hardware getestet
- [x] Fernsteuerung im WLAN: am Computer simuliert, nicht an Hardware getestet
- [x] **1. Look:** 3D-Entwurf freigegeben
- [ ] **2. Tischtest und Messen:** [Tischtest](firmware/README_De.md#tischtest), Liste oben
- [ ] **3. Passtest:** Streifen mit allen Ausschnitten und zwei Schwanzgliedern drucken
- [ ] **4. CAD:** alle Teile, mit Prüfung auf Kollisionen und Schraubenzugang
- [ ] **5. Probeaufbau:** drucken, zusammenbauen, fahren
- [ ] **6. Fertigstellen:** STLs, Platten, Bilder, Aufbauanleitung (Englisch + Deutsch)
- [ ] **7. Release:** Version `0.2`, Changelog, Tag `v0.2`

## Was hier liegt

| Pfad | Stand |
|---|---|
| [`wiring_De.md`](wiring_De.md) | Verdrahtung für v0.2, noch nicht getestet |
| [`firmware/`](firmware/README_De.md) | Firmware für den ESP32-S3, meldet sich als `0.2-dev` |
| [`lessons_learned_De.md`](lessons_learned_De.md) | Was v0.1 uns gezeigt hat |
| [`tools/`](tools/README_De.md) | Skripte für Verdrahtung, Platten, Bilder, Zeichnungen und Banner |
| `kittybot.sc` | Noch das unveränderte v0.1-Design, nur als Maßreferenz. Wird in Schritt 4 ersetzt |
