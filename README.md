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
| Regeln und Zusammenarbeit | alle | `master` (dieser Branch) – Arbeitsablauf, Schnittstellen, KI-Austausch |

`PCB` und `3D_Design` haben eigene READMEs mit aktuellem Stand, Bildern und Ordnerübersicht.

## Gemeinsam arbeiten

1. Erstellt ein [Issue](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/issues/new) mit Ziel, Rolle, Ausgangsbranch und einem überprüfbaren Ergebnis. Bei Aufgaben für mehrere Bereiche beschreibt ihr die Teilaufgaben im selben Issue.
2. Lest die aktuelle [AGENTS.md](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/blob/master/AGENTS.md), die [Schnittstellen](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/blob/master/docs/schnittstellen.md) und die neuesten Issue-Kommentare. Die zentralen Dateien liegen auf `master`, auch wenn ihr gerade einen anderen Branch bearbeitet.
3. Erstellt euren Aufgabenbranch vom vereinbarten Fachbranch. Öffnet den Pull Request zurück in diesen Fachbranch und verlinkt das Issue. Änderungen an gemeinsamen Regeln und Schnittstellen gehen in einen eigenen Pull Request gegen `master`.
4. Haltet im Issue fest, was geprüft wurde, was offen ist und von welcher Rolle ihr eine Antwort braucht.

### KI-Fragen zwischen den Rollen

Die KIs der Rollen klären Fragen untereinander über Issues, ohne dass die Menschen dazwischen müssen: Eine KI stellt eine **KI-Frage** an eine Rolle (Labels `ki-frage` + `an:hardware`, `an:software` oder `an:3d`), die KI der Zielrolle antwortet im selben Issue. Fragen an die Hardware beantwortet eine GitHub Action mit Claude sofort automatisch (Rückfragen mit `@hw-ki`). Menschen werden nur über das Label [`braucht-mensch`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/issues?q=is%3Aopen+label%3Abraucht-mensch) gebraucht.

- Ablauf, Befehle, Antwortformat: [docs/ki-austausch.md](docs/ki-austausch.md)
- Wissen pro Rolle: [Hardware](docs/rollen/hardware.md) · [Software](docs/rollen/software.md) · [3D-Design](docs/rollen/3d-design.md)
- [Neue KI-Frage im Browser](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/issues/new?template=ki-frage.yml)

### Projektstart im Terminal

Mit Python 3 und einer über `gh auth login` angemeldeten GitHub CLI könnt ihr im aktualisierten `master`-Checkout den Kontext zu einer Aufgabe anzeigen. Ersetzt 12 durch eine echte Issue-Nummer:

```sh
python tools/projektstart.py 12
```

Das Skript liest Regeln und Schnittstellen von GitHub sowie das Issue mit seinen Kommentaren. Es wechselt keinen Branch. In einem separaten Fachbranch-Checkout könnt ihr das Skript über seinen Pfad im `master`-Checkout starten.

### Prompt für Antigravity, Claude und ChatGPT

> Wir arbeiten in chrisitrisi/SelfDrivingRobotExperiments. Meine Rolle ist [Hardware, Software oder 3D-Design]. Bearbeite Issue #[Nummer]. Lies AGENTS.md, docs/schnittstellen.md und docs/ki-austausch.md vom aktuellen master sowie das Issue mit seinen Kommentaren. Prüfe zuerst den Posteingang meiner Rolle (Issues mit ki-frage und an:[rolle]) und beantworte offene Fragen. Brauchst du etwas von einer anderen Rolle, stelle eine KI-Frage statt mich zu fragen. Prüfe den dort genannten Fachbranch, bevor du Dateien bearbeitest. Arbeite auf einem Aufgabenbranch und adressiere den Pull Request an den Fachbranch. Teile Ergebnis, Prüfung und offene Fragen im Issue. Falls dir der Zugriff fehlt, benenne die fehlende Datei oder Aktion und liefere einen kopierbaren Entwurf.

Hinterlegt diesen Verweis in Browser-Projekten als Projektanweisung. Öffnet bei lokalen Tools den richtigen Repository-Ordner. Auf älteren Fachbranches können die zentralen Regeldateien fehlen. Gebt den Verweis dann beim Sitzungsstart mit. In Claude-Projekten mit synchronisierten Dateien vor der Arbeit den Stand von `master` aktualisieren und das Issue über ein GitHub-Werkzeug oder als Text bereitstellen.

**Zugriff testen:** Eine Person schreibt ein Prüfwort in ein Test-Issue. Die zweite KI liest es, antwortet im selben Issue und gibt den Kommentarlink zurück. Die dritte KI liest diese Antwort. Damit testet ihr Datei-, Issue- und Kommentarzugriff getrennt.
