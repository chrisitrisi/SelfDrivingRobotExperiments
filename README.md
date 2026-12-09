# Tumbler – Elektronik (PCB)

Branch **`PCB`** des Diplomarbeitsprojekts [SelfDrivingRobotExperiments](https://github.com/chrisitrisi/SelfDrivingRobotExperiments): Hauptplatine und Liniensensor für den selbstfahrenden, selbst einparkenden Roboter „Tumbler“. Verantwortlich: Hardware (Christopher). Entworfen in KiCad 10.

| Hauptplatine – Oberseite | Unterseite |
|---|---|
| ![Hauptplatine oben](PCB/Tumbler_Mainboard/Fertigung/Ansicht_oben.png) | ![Hauptplatine unten](PCB/Tumbler_Mainboard/Fertigung/Ansicht_unten.png) |

## Stand

| Platine | Revision | Status |
|---|---|---|
| [Hauptplatine](PCB/Tumbler_Mainboard) | **Rev. 2.5e** (09.12.2026) | ERC 0, DRC 0 Fehler / 0 offen / 0 Parität, Fertigungsdaten für JLCPCB fertig |
| [Liniensensor](PCB/Liniensensor_Redesign) | **R3.1** (26.11.2026) | DRC 0, Fertigungsdaten fertig |

## Hauptplatine

4 Lagen (Signal / GND / Signal / Signal, 1 oz innen und außen), 77 × 81 mm.

- **Steuerung:** ESP32-S3-WROOM-1-N8, USB-C zum Programmieren (nativer USB des ESP32-S3)
- **Antrieb:** Motortreiber TB6612FNG für zwei Motoren mit Encodern (Pegelwandler SN74LVC244A)
- **Akku:** 3S (Standard) oder 2S über 0-Ω-Brücken, Verpolschutz und Über-/Unterspannungsabschaltung (LTC4365), Sicherung, Fahrfreigabe mit Schalter (TPS3700)
- **Versorgung:** 5 V und 3,3 V über zwei Schaltregler (AP63205 / AP63200), optionaler 2S-Lader über USB-C (BQ25886)
- **Sensorik:** 8 ToF-Abstandssensoren (VL53L0X) über I²C-Multiplexer TCA9548A, IMU ICM-42670-P, Anschluss für den Liniensensor, Ultraschall, Akkumessung
- **Sonstiges:** 8 RGB-LEDs (WS2812B-2020), 3 Taster, Testpunkte

Details: [README der Hauptplatine](PCB/Tumbler_Mainboard/README.md), [Schaltungsbeschreibung](PCB/Tumbler_Mainboard/README_Schaltplan.md), [Schaltplan als PDF](PCB/Tumbler_Mainboard/Tumbler2_Redesign.pdf), [Pinbelegung](PCB/Tumbler_Mainboard/Pinbelegung.csv).

## Liniensensor

2 Lagen, 76 × 32 mm. Sechs Reflexlichtschranken CNY70 mit analogen Ausgängen an den ADC des ESP32-S3. Der LED-Strom wird über eine Stromsenke geregelt und ist dadurch bei 2S und 3S gleich. Anschluss über ein 10-poliges JST-GH-Kabel.

Details: [README des Liniensensors](PCB/Liniensensor_Redesign/README.md), [Auslegung](PCB/Liniensensor_Redesign/Hinweise.md).

## Bestellen

Die Anleitung mit allen Upload-Dateien steht in [`PCB/Tumbler_Mainboard/Fertigung/README.md`](PCB/Tumbler_Mainboard/Fertigung/README.md). Kurzfassung für die Hauptplatine:

- `Gerber_JLC_Hauptplatine.zip`, 4 Lagen, **1 oz Innenkupfer**
- Standard PCBA, nur Oberseite: `BOM_JLC.csv` + `CPL_JLC.csv`
- Von Hand löten: J1, J3, J5, SW4 sowie auf der Unterseite R90, R91 und C30 (R91 ist für den Überspannungsschutz bei 3S nötig)

## Ordner

| Ordner | Inhalt |
|---|---|
| [`PCB/Tumbler_Mainboard`](PCB/Tumbler_Mainboard) | KiCad-Projekt der Hauptplatine, Bibliotheken und 3D-Modelle |
| `…/Fertigung` | Gerber, Bohrdaten, BOM/CPL für JLCPCB, Bestückungspläne, Ansichten |
| `…/Mechanik` | Kontur, Bohrbild, STEP-Modelle, Gehäuse-Bezugspunkte |
| `…/Pruefung` | DRC-/ERC-Berichte und Prüfergebnisse |
| `…/Software` | Hinweise und Issue-Entwürfe für die Firmware |
| [`PCB/Liniensensor_Redesign`](PCB/Liniensensor_Redesign) | KiCad-Projekt des Liniensensors mit Fertigung, Mechanik und Prüfung |
| [`PCB/Archiv`](PCB/Archiv) | Alte Platine (KiCad 9), Liniensensor R1 und Sicherungskopien |

## Entwicklung

| Stand | Änderung |
|---|---|
| Alte Platine | ESP32-WROOM-32E, Linearregler, Motortreiber-Modul, ohne Akkuschutz |
| Stufe 1 (04.11.) | Signalteil neu, Liniensensor-Anschluss, 6 ADC-Kanäle |
| Rev. 2.0–2.2 | Stromversorgung neu (Schutz, Fahrfreigabe, Schaltregler, USB-C-Laden), IMU, Akkumessung |
| Rev. 2.3–2.4 | 4 Lagen, I²C-Multiplexer, 8 ToF-Anschlüsse |
| Rev. 2.5 | Akku 2S/3S umschaltbar |
| Rev. 2.5a–2.5c | Korrekturen vor der Bestellung, 3S als Standard, JLC-Fertigungsdaten |
| Rev. 2.5d | Bauteile von der Unter- auf die Oberseite, lieferbarer 3,3-V-Regler |
| Rev. 2.5e | Vias aus fremden Pads entfernt |

Die vollständige Revisionsliste steht im [README der Hauptplatine](PCB/Tumbler_Mainboard/README.md).

## Weitere Bereiche

- 3D-Design (Chassis): Branch [`3D_Design`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/3D_Design)
- Software: Branch [`code`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/code)
- Diplomarbeit: Branch [`Dokumentation`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/Dokumentation)
