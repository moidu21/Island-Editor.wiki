# Natürliches Aussehen und Vorschau

Anno1800IslandTool **46.228**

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

## Detaillierte Vorschau

**Detailliertes GPU-Rendering** mischt Geländeschichten während der Darstellung. Jedes Material behält seine gekachelten Texturen; die Zoomdetails sind dadurch nicht auf ein einziges Bild der gesamten Insel begrenzt. Der Shader kombiniert Gewichte, Masken, Normalen, Glanz und Tintmaps. Die Qualitätsstufe wählt Materialtexturen bis zu 256, 512 oder 1024 Pixeln; die höchste Stufe benötigt mehr Grafikspeicher.

**Bodendetails und Glanz** vergleicht den Boden mit und ohne Normalen und Reflexionen. Im Projekt durch **Natürliches Geländeaussehen** gespeicherte benutzerdefinierte Normalen werden verwendet, wenn sie zum Material passen. Nach Änderungen an Materialien oder Details übernehmen Sie diese ins Projekt und aktualisieren die Vorschautexturen. Die Anzeige erzeugt keine Projektressourcen neu.

Der detaillierte Modus ergänzt bodenabhängiges Umgebungslicht und Kontaktschatten, wenn **Grafiklast reduzieren** deaktiviert ist. Sonne und Umgebungslicht bleiben einstellbar. Wasserfarbe und Transparenz hängen von der geschätzten Geländetiefe ab, mit Küstenübergang, zwei Wellenbewegungen und blickwinkelabhängigen Himmelsspiegelungen. Der Himmel wird angenähert gespiegelt; eine vollständige Spiegelung aller Szenenobjekte erfolgt nicht. **Wasser animieren** kann die Wellenbewegung anhalten.

Dekorationen verwenden verfügbare Modelle in voller Auflösung, detailliertere Texturen sowie vorhandene Normalen- und Glanztexturen. Laubränder erhalten einen schmalen Transparenzübergang. Bei fehlenden Modellen gelten die üblichen Ersatzdarstellungen und Hinweise.

Deaktivieren Sie **Detailliertes GPU-Rendering**, um zum sparsamen Modus zurückzukehren: zusammengesetztes Geländebild, weniger detaillierte Dekorationen und einfacheres Wasser. **Grafiklast reduzieren** senkt zusätzlich Schattenauflösung und Animationsfrequenz, ohne den detaillierten Modus verlassen zu müssen.

Die Vorschau verwendet Editor-Shader und Spielressourcen; sie bildet die Anno-1800-Engine nicht exakt nach. Diese Einstellungen verändern weder Höhen, Flüsse oder Küstenbereiche noch exportierte Dateien. Prüfen Sie das endgültige Ergebnis im Spiel.

## Felsen, Vegetation und Wasser

Das GPU-Rendering verwendet an steilen Hängen seitliche Projektionen, um gestreckte Felstexturen zu reduzieren. Ebenen, Gewichtungen und bemalte Bereiche bleiben unverändert. Anisotrope Filterung verbessert schräg betrachtete Texturen; gepolsterte Geländetexturen begrenzen Übergänge zwischen Materialien.

Das Laub behält die Transparenz seiner Texturen. Die Beleuchtung berücksichtigt beide Seiten und eine geringe Lichtdurchlässigkeit; die Blattfarbe wird mit der Textur multipliziert. Gefilterte Schatten und Umgebungslicht verringern übermäßig dunkle Flächen.

Deaktivieren Sie **Grafiklast reduzieren** für stärkere Kantenglättung, Geländespiegelungen im Wasser und entfernungsabhängige Geometriedetails. Bei der Navigation verwendet die Nahansicht das feinste verfügbare native Netz innerhalb des Anzeigebudgets; die Fernansicht nutzt eine gröbere Stufe, sofern vorhanden. LOD 2 ist die erste nutzbare Geometriestufe; LOD 0 und 1 enthalten Metadaten. Die Vorschau erfindet keine neuen Bergkämme. Werkzeuge behalten ihren Arbeits-LOD und den Rückgängig-Verlauf. Die Kamera wird nicht neu zentriert.

Die Meerestiefe wird aus den Geländedreiecken geschätzt, mit Transparenzübergängen und Schaum am Ufer. Flusswellen folgen den Pfadkoordinaten und laufen an den Rändern weich aus. Flussflächen behalten eine visuelle Mindesttiefe, wenn sie bündig auf dem nativen Gelände liegen. Spiegelungen verwenden eine vereinfachte Darstellung der Geländehöhe und -farbe ohne Bäume und Gebäude. Im Sparmodus bleiben Himmelsspiegelungen erhalten.

Diese Effekte betreffen nur die Anzeige. Höhen, gespeicherte Materialien, Flüsse, Küstenbereiche und exportierte Dateien werden nicht verändert. Vergleichen Sie das Ergebnis mit dem Spiel bei ähnlicher Perspektive und Beleuchtung.

## Geländematerialien und Beleuchtung

Die detaillierte Darstellung passt Berechnungen aus den Spiel-Shadern an den Renderer des Editors an. Übergänge zwischen Geländeprojektionen berücksichtigen neben der Neigung auch die Alpha-Masken der Texturen. Detailnormalen folgen diesen Projektionen.

Die Glanztextur bestimmt die Rauheit des Bodens für die GGX-Beleuchtung; Gelände bleibt nichtmetallisch. Beim arktischen Materialsatz werden die Kanäle für Eis und Schnee getrennt interpretiert. Gelände- und Laubfarben werden im linearen Farbraum beleuchtet und anschließend für die Anzeige umgewandelt.

Das Laub behält transparente Ausschnitte, beidseitige Beleuchtung und Lichtdurchlässigkeit. Die Umgebungsverdeckung im Bildschirmraum wird auf Laub nicht angewendet, damit einzelne Blattdreiecke nicht hervortreten. Sonnenschatten bleiben aktiv.

Diese Anpassungen funktionieren in der detaillierten Vorschau, ohne Annos vollständige native Shader zu laden. Enbesa-spezifische Vegetationseffekte, Licht unter Eis und die vollständige indirekte Beleuchtung des Spiels werden nicht nachgebildet. Der einfache Modus behält seine vereinfachte Darstellung. Inseldaten und Export bleiben unverändert.
