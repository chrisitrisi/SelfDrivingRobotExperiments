# Tumbler – Chassis und 3D-Modelle

Branch **`3D_Design`** des Diplomarbeitsprojekts [SelfDrivingRobotExperiments](https://github.com/chrisitrisi/SelfDrivingRobotExperiments): Chassis und Gehäuse für den selbstfahrenden, selbst einparkenden Roboter „Tumbler“. Verantwortlich: 3D-Design (Morabi).

![v11 Kompakt-Chassis: Ansichten und DMU-Kollisionsprüfung](3D_Design-Modelling/v11_Kompakt/v11_Compact_Chassis_NoLiDAR_WithLineSensor_Preview.png)

## Aktueller Stand: v11 Kompakt-Chassis (02.12.2026)

120 × 179 × 25,5 mm, flache 4-mm-Bodenplatte (ohne Stützen druckbar), Akkufach mit Gurtschlitzen, Schiebeschalter, schlanke Halterung für den Liniensensor, Dome H1–H4 für die Hauptplatine, 4 × M3-Sechskantmuttern vorne und 8 × M4 am Heck. Die DMU-Prüfung mit Hauptplatine, Liniensensor, Akku, Schalter und Motoren (GA37-520) zeigt keine Kollision.

| Datei | Zweck |
|---|---|
| [`v11_Compact_Chassis_NoLiDAR_WithLineSensor.step`](3D_Design-Modelling/v11_Kompakt/v11_Compact_Chassis_NoLiDAR_WithLineSensor.step) | CAD-Austausch (z. B. Fusion, FreeCAD, KiCad-Abgleich) |
| [`v11_Compact_Chassis_NoLiDAR_WithLineSensor_BambuLab_P1S_Ready.stl`](3D_Design-Modelling/v11_Kompakt/v11_Compact_Chassis_NoLiDAR_WithLineSensor_BambuLab_P1S_Ready.stl) | Druckfertig ausgerichtet für Bambu Lab P1S |
| [`v11_Compact_Chassis_NoLiDAR_WithLineSensor.stl`](3D_Design-Modelling/v11_Kompakt/v11_Compact_Chassis_NoLiDAR_WithLineSensor.stl) | Netz in Fahrzeugkoordinaten |

## Ordner

| Ordner | Inhalt |
|---|---|
| [`3D_Design-Modelling/v11_Kompakt`](3D_Design-Modelling/v11_Kompakt) | **Aktuell.** Kompakt-Chassis ohne LiDAR-Pods, mit Liniensensor |
| [`3D_Design-Modelling/v10`](3D_Design-Modelling/v10) | Druckfertiges Chassis v10, Variante ohne Sensoren, Variante mit Liniensensor, Schalter-Halteclip |
| [`3D_Design-Modelling/v9_Druck`](3D_Design-Modelling/v9_Druck) | Erfolgreich gedrucktes Chassis v9 (PETG, P1S) mit [Druckanleitung](3D_Design-Modelling/v9_Druck/Druckanleitung.md) |
| [`3D_Design-Modelling/Archiv/v1_bis_v8`](3D_Design-Modelling/Archiv/v1_bis_v8) | Frühere Stände: Fusion-Dateien, Skripte, Exporte und Vorschaubilder v1–v8 |

## Zusammenhang mit der Elektronik

- Hauptplatine und Liniensensor: Branch [`PCB`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/PCB/PCB). Dort liegen auch die STEP-Modelle der bestückten Platinen (`PCB/Tumbler_Mainboard/Mechanik`, `PCB/Liniensensor_Redesign/Mechanik`) und die Gehäuse-Bezugspunkte.
- Software: Branch [`code`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/code).
- Diplomarbeit: Branch [`Dokumentation`](https://github.com/chrisitrisi/SelfDrivingRobotExperiments/tree/Dokumentation).
