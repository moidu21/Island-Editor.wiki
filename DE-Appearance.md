# Natürliches Aussehen und Vorschau

Anno1800IslandTool **46.223**

[Français](FR-Appearance) · [English](EN-Appearance) · [Deutsch](DE-Appearance)

[← Inhalt](DE-Home)

## Natürliches Geländeaussehen

Öffnen Sie **Materialien → Einstellungen → Natürliches Geländeaussehen…**. Ein Kontrollkästchen kombiniert:

- feine Details passend zu den verwendeten Materialien;
- stärkere Felsrisse;
- an das Gelände angepasste Farbvariationen;
- eine allmähliche Aufhellung hoher felsiger Gipfel, ausschließlich im Biom **moderate**.

Die Aufhellung wirkt wie Schnee, fügt aber keine Schneeschicht hinzu. Höhen und Mesh bleiben unverändert. Die Option rundet Bergumrisse nicht ab und beseitigt keine Geländefacetten.

### Effekt anwenden

1. Bemalen Sie das Gelände mit den gewünschten Materialien.
2. Aktivieren Sie das natürliche Aussehen und klicken Sie in diesem Fenster auf **Auf Projekt anwenden**.
3. Warten Sie auf die Vorbereitung. Nur benötigte Ressourcen werden aus den Spielarchiven entpackt. Ein bereits bekannter Spielordner wird wiederverwendet.
4. Klicken Sie anschließend im Materialbereich auf **Auf Projekt anwenden**, um die Tintmaps zu erstellen.
5. Prüfen Sie die Vorschau und exportieren Sie die kompilierte Insel zum Test im Spiel.

Zum Ausschalten entfernen Sie das Häkchen und wiederholen die Anwendungsschritte. Nach einer neuen Bemalung wenden Sie die Option erneut an, damit neu verwendete Materialien berücksichtigt werden.

## Was beeinflusst das Ergebnis?

| Bestandteil | Wirkung |
| --- | --- |
| Material | Grundaussehen: Fels, Gras, Sand und weitere Oberflächen. |
| Normalmap | Kleine scheinbare Vertiefungen und Erhöhungen, die auf Licht reagieren. |
| Tintmap | Farb- und Helligkeitsvariationen auf der Insel. |
| Mesh | Tatsächliche Geländeform und Bergumrisse. |

Materialdetails bleiben wiederholte Texturen. Tintmaps ergänzen Variationen passend zum Inselrelief. Die aktuelle Vorschau zeigt Tintmaps, aber **noch nicht die neuen privaten Normalmaps** dieser Option. Deren vollständige Wirkung beurteilen Sie im Spiel.

## Ansichten im Materialien

| Schaltfläche | Anzeige |
| --- | --- |
| DirectX-3D-Ansicht | Arbeitsansicht zum Prüfen oder Malen. |
| Spielvorschau | Öffnet eine Vorschau mit Spielressourcen. |
| Technische 2D-Ansicht | Flache Darstellung der Materialverteilung. |
| Gelände einpassen | Richtet die Kamera auf das Gelände aus. |
| Technische Farben | Zeigt Arbeitsfarben statt der endgültigen Spielfarben. |

**Spieltexturen in der 3D-Ansicht verwenden** und **Auch DDS-Tintmaps der Insel anwenden** steuern die Darstellung der Materialansicht.

## Spielvorschau in GPU 3D

**Spielvorschau aktivieren** zeigt Oberflächen mit Spielressourcen. **Spielordner auswählen** legt den Installationsort fest oder korrigiert ihn. **Texturen aktualisieren** lädt die Darstellung nach Änderungen neu.

**Sparsam / Ausgewogen / Detailliert** bestimmt die Texturauflösung der Vorschau. **Grafiklast reduzieren** vereinfacht die Darstellung. Das Ausschalten von **Wasser animieren** reduziert die Aktivität bei ruhender Ansicht.

**Ozean anzeigen**, **Dekoration anzeigen**, **Flüsse anzeigen** und **Technische Hilfslinien anzeigen** steuern die Sichtbarkeit. Sonne, Umgebungslicht und Schatten helfen beim Prüfen unter verschiedenen Lichtverhältnissen. Sie ersetzen nicht die Beleuchtungseinstellungen der Spielsitzung.

Vergleichen Sie Versuche bei ähnlichem Blickwinkel, Abstand und Licht. Eine andere Beleuchtung kann Details verdecken oder verstärken.


## Neuerungen

Der Boden-Seed erzeugt reproduzierbare Varianten mit großen, mittleren und kleinen Flecken. Die Erzeugung unterstützt die verschiedenen regionalen Biome einschließlich arktischer Schneeböden. Strände, Küsten und Meeresböden bleiben geschützt. Geändert werden Materialien und Gewichte, nicht die Geländehöhe.

[Regionen und Navigation](DE-Regions) · [World-Machine-Import](DE-WorldMachine)

## Bodendetails in der Vorschau

Im Reiter **Spielvorschau** verwendet **Bodendetails und Glanz** die Normalen- und Glanztexturen der Spielmaterialien. Kleine Oberflächendetails reagieren auf Licht und Reflexionen variieren zwischen Bodenschichten. Deaktivieren Sie die Option zum Vergleich, ohne Texturen neu zu berechnen. Normalen verwenden dieselben Masken und dieselbe Mischreihenfolge wie die Farben. Fehlende Detailtexturen erhalten neutrale Werte.

Die Qualitätsstufe wählt ein Geländebild mit 1024, 2048 oder 4096 Pixeln und Quelltexturen mit bis zu 256, 512 beziehungsweise 1024 Pixeln. Höhere Qualität benötigt mehr Speicher. Die Darstellung verwendet weiterhin ein zusammengesetztes Bild für die gesamte Insel; die Detailauflösung beim Zoomen bleibt dadurch begrenzt. Es handelt sich um eine Annäherung im Renderer des Editors, nicht um die Ausführung der Anno-1800-Shader. Die Option verändert weder Höhen, Flüsse oder Küstenbereiche noch die für das Spiel exportierten Dateien.
