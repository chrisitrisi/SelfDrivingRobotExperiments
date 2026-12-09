# Tumbler – selbstfahrender Roboter

Diplomarbeit zu dritt: Ein vorgegebenes Modellfahrzeug wird zu **„Tumbler“**, einem Roboter, der selbstständig fährt und einparkt. Dafür entwickeln wir eine eigene Platine, schreiben die Fahrzeugsoftware neu und konstruieren ein eigenes, 3D-gedrucktes Chassis.

| Hauptplatine (Rev. 2.5e) | Chassis (v11 Kompakt) |
|---|---|
| ![Hauptplatine](https://raw.githubusercontent.com/chrisitrisi/SelfDrivingRobotExperiments/PCB/PCB/Tumbler_Mainboard/Fertigung/Ansicht_oben.png) | ![Chassis](https://raw.githubusercontent.com/chrisitrisi/SelfDrivingRobotExperiments/3D_Design/3D_Design-Modelling/v11_Kompakt/v11_Compact_Chassis_NoLiDAR_WithLineSensor_Preview.png) |

## Was Tumbler kann

- **Steuerung:** ESP32-S3 mit eigener 4-Lagen-Hauptplatine
- **Antrieb:** zwei Gleichstrommotoren mit Encodern, Motortreiber TB6612FNG
- **Sensorik:** Anschlüsse für 8 ToF-Abstandssensoren (I²C-Multiplexer), Liniensensor mit 6 Kanälen, IMU, Ultraschall
- **Energie:** 3S- oder 2S-Lithium-Akku mit Verpolschutz, Über-/Unterspannungsabschaltung und Fahrfreigabe

## Team und Branches

| Bereich | Wer | Branch |
|---|---|---|
| Hardware / Platinen | Christopher | [`PCB`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/PCB) – Hauptplatine und Liniensensor (KiCad), Fertigungsdaten |
| Software | Adem | [`code`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/code) – Firmware (ESP-IDF); Versuche in [`Main_code`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/Main_code) und [`Test`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/Test) |
| 3D-Design | Morabi | [`3D_Design`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/3D_Design) – Chassis und Gehäuse (STEP, STL, Druckdaten) |
| Diplomarbeit | alle | [`Dokumentation`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/Dokumentation) – schriftliche Arbeit (LaTeX) |
| Regeln und Zusammenarbeit | alle | `master` (dieser Branch) – Arbeitsablauf und [Schnittstellen](docs/schnittstellen.md) |

`PCB` und `3D_Design` haben eigene READMEs mit aktuellem Stand, Bildern und Ordnerübersicht.

## Gemeinsam arbeiten

1. Erstellt ein [Issue](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/issues/new) mit Ziel, Rolle, Ausgangsbranch und einem überprüfbaren Ergebnis. Bei Aufgaben für mehrere Bereiche beschreibt ihr die Teilaufgaben im selben Issue.
2. Lest die [Schnittstellen](docs/schnittstellen.md) zwischen Hardware, Software und 3D-Design und die neuesten Issue-Kommentare. Die gemeinsamen Dateien liegen auf `master`, auch wenn ihr gerade einen anderen Branch bearbeitet.
3. Erstellt euren Aufgabenbranch vom vereinbarten Fachbranch. Öffnet den Pull Request zurück in diesen Fachbranch und verlinkt das Issue. Änderungen an gemeinsamen Regeln und Schnittstellen gehen in einen eigenen Pull Request gegen `master`.
4. Haltet im Issue fest, was geprüft wurde, was offen ist und von welcher Rolle ihr eine Antwort braucht.
