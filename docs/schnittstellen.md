# Schnittstellen zwischen Hardware, Software und 3D-Design

Hier steht, was die drei Bereiche voneinander brauchen und wo die verbindlichen Angaben liegen. Bei Widerspruch gilt die verlinkte Quelldatei im jeweiligen Branch.

## Hauptplatine ↔ Chassis

| Was | Stand | Quelle (Branch `PCB`) |
|---|---|---|
| Platinenumriss und Bohrungen | 77 × 80,5 mm, 4 Bohrungen 3 mm (H1–H4) | [`Mechanik/Kontur_und_4_Bohrungen.dxf`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/PCB/PCB/Tumbler_Mainboard/Mechanik) |
| Steckerpositionen (mm, Ursprung links unten, Y nach oben) | J1 Akku, J2 Liniensensor, J4 USB-C, J6/J7 Motoren, J8–J15 ToF, SW4 RUN/OFF | [`Mechanik/Gehauese_Bezugspunkte.csv`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/blob/PCB/PCB/Tumbler_Mainboard/Mechanik/Gehauese_Bezugspunkte.csv) |
| 3D-Modelle der Platinen | Hauptplatine bestückt und unbestückt, Liniensensor | [`Tumbler_Mainboard/Mechanik`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/PCB/PCB/Tumbler_Mainboard/Mechanik), [`Liniensensor_Redesign/Mechanik`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/PCB/PCB/Liniensensor_Redesign/Mechanik) |
| Antenne | ESP32-S3-Antenne ragt rechts ca. 6 mm über die Kante, davor kein Metall | `Gehauese_Bezugspunkte.csv` (U3) |
| Chassis | v11 Kompakt mit Domen H1–H4, Akkufach, Schalter- und Liniensensor-Halterung | Branch [`3D_Design`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/3D_Design) |

## Hauptplatine ↔ Firmware

| Was | Stand | Quelle (Branch `PCB`) |
|---|---|---|
| Controller | ESP32-S3-WROOM-1-N8 (8 MB Flash, kein PSRAM), Programmieren über USB-C (GPIO 19/20), UART0 an J3 | [`README_Schaltplan.md`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/blob/PCB/PCB/Tumbler_Mainboard/README_Schaltplan.md) |
| Pinbelegung aller GPIOs | Motoren, Encoder, Liniensensor, I²C, LEDs, Taster, Akkumessung | `README_Schaltplan.md`, [`Pinbelegung.csv`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/blob/PCB/PCB/Tumbler_Mainboard/Pinbelegung.csv) (Liniensensor) |
| I²C | SDA GPIO 13, SCL GPIO 14, IMU ICM-42670-P = 0x68, Multiplexer TCA9548A = 0x70 | `README_Schaltplan.md` |
| Akku 2S/3S | Akkutyp beim Start erkennen, Abschaltung je Zelle, PWM an Akkuspannung anpassen, Bremsrampen | [`Software/Hinweise_Software_Rev2.5.md`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/PCB/PCB/Tumbler_Mainboard/Software) |
| Firmware | ESP-IDF (C++), VL53L0X-Komponente; vorhandener Code noch für den alten ESP32-WROOM-32E (SDA 21 / SCL 22) | Branch [`code`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/code), Issue #3 |

## ToF-Abstandssensoren

Acht VL53L0X (GY-530) hängen über den I²C-Multiplexer TCA9548A an der Hauptplatine, je Sensor ein Kanal, alle mit Adresse 0x29, ohne XSHUT. Vor jedem Zugriff genau einen Kanal aktivieren.

| Anschluss | Kanal | Lage auf der Platine | Einbauort am Chassis |
|---|---|---|---|
| J8 | CH0 | vorne | vorne |
| J9 | CH1 | rechts vorne | rechts vorne |
| J10 | CH2 | rechts Mitte | rechts Mitte |
| J11 | CH3 | rechts hinten | rechts hinten |
| J12, J13 | CH4, CH5 | vorne links | offen |
| J14 | CH6 | Hinterkante | offen |
| J15 | CH7 | hinten links | offen |

Lötpads je Anschluss: 1 VIN (+5 V), 2 GND, 3 SCL, 4 SDA. Das Chassis v11 hat noch keine Halterungen für die ToF-Sensoren; Einbauorte und Kabellängen stimmen Hardware und 3D-Design ab.

## Liniensensor

Eigene Platine, 6 Kanäle (CNY70), Anschluss J2 (JST GH 10-polig) an GPIO 4, 5, 6, 7, 9, 10 (alle ADC1). Läuft an 2S und 3S ohne Umbau. Quelle: [`PCB/Liniensensor_Redesign`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/PCB/PCB/Liniensensor_Redesign).
