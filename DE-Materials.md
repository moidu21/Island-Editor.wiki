# Materialien malen

[Français](FR-Materials) · [English](EN-Materials) · [Deutsch](DE-Materials)

[← Inhalt](DE-Home)

Der Materialeditor bestimmt die Oberfläche: Gras, Erde, Fels, Sand, Schnee und weitere Materialien. Er verändert nicht die Geländeform. Die Werkzeuge liegen unter **Malen**, **Topologie** und **Einstellungen**.

## Biom auswählen

Verwenden Sie das Materialset des gewünschten Bioms. **Materialset laden…** öffnet ein Set aus einer Datei; **Verwenden** wählt das angebotene Set. Die Option zum Übernehmen des Verweises in den Export hält die Zuordnung zur Insel fest. Die Auswahl wird mit der GPU-3D-Ansicht geteilt.

## Von Hand malen

| Einstellung | Zweck |
| --- | --- |
| Malmodus aktiviert | Erlaubt Malen in der bearbeitbaren Ansicht. |
| Einfaches Material | Malt das ausgewählte Material. |
| Eigene Geländezelle | Malt eine in den Einstellungen vorbereitete Mischung. |
| Radius | Ändert die Pinselgröße. |
| Stärke | Dosiert die Pinselwirkung. |
| Weicher Abfall | Erzeugt weichere Übergänge am Rand. |
| Pickup | Nimmt eine vorhandene Zelle auf, um ihre Mischung wiederzuverwenden. |
| Mit aufgenommener Zelle malen | Verwendet die aufgenommene Mischung statt eines einzelnen Materials. |
| Pickup löschen | Löscht die aktuelle Aufnahme. |
| Erstellte Strandzonen schützen | Verhindert das Übermalen geschützter Strandbereiche. Sand an anderen Stellen kann bearbeitbar bleiben. |
| Rückgängig / Wiederherstellen | Nimmt Malvorgänge zurück oder stellt verfügbare Verlaufsschritte wieder her. |
| Auf Projekt anwenden | Übernimmt die Bemalung und bereitet die Tintmaps des Projekts vor. |

In 2D nimmt ein Rechtsklick eine Zelle auf. In der 3D-Materialansicht verwenden Sie **Strg+Rechtsklick**. Bei aktivem Malmodus malt die linke Maustaste. **Strg+Mausrad** ändert den Zoom der 2D-Karte.

## Automatisch nach Topologie malen

Die Topologie untersucht Neigung und Geländeform, um Materialien zu verteilen.

| Auswahl | Bereich |
| --- | --- |
| Flache Fläche | Ebenen und fast waagerechter Boden. |
| Sanfter Hang | Mäßig geneigtes Gelände. |
| Steiler Hang | Steile Berghänge. |
| Grat | Lokal hervortretende Bereiche. |
| Mulde | Vertiefungen und lokal eingeschnittene Bereiche. |

**Empfohlene Biomeinstellungen** stellt eine Ausgangsbasis für das Biom her. Verwenden Sie diese vor eigenen Anpassungen.

- **Flach bis**: Ein höherer Wert ordnet mehr Hänge den flachen Flächen zu.
- **Steiler Hang ab**: Ein niedrigerer Wert lässt Hangmaterial früher erscheinen.
- **Grat-/Muldenschwelle**: Ein niedrigerer Wert erhöht die Empfindlichkeit.
- **Radius (Felder)**: Kleine Werte betrachten lokale Formen, größere eine weitere Umgebung.
- **Mehrschichtige Biomzellen**: Verwendet von Originalinseln abgeleitete Mischungen statt einfacher Materialflächen.
- **Auf Land über Wasser begrenzen**: Vermeidet die Bemalung des Meeresbodens.
- **Reine Wasser-/Strandzellen ausschließen**: Bewahrt solche Zellen; gemischte Zellen mit Landanteil können sich dennoch ändern.

**Topologieansicht anzeigen** dient zur Kontrolle. **Bild aus Topologie aktualisieren** überträgt die Verteilung auf die Arbeitskopie. Klicken Sie anschließend auf **Auf Projekt anwenden**. Die Vorschau allein übernimmt die Bemalung nicht.

## Zellen und Schwellen

Unter **Einstellungen → Geländezelle erstellen/formen** sind *Slots* Bestandteile einer Materialmischung, keine Gebäudestandorte.

**ID einsetzen** fügt das Material in einen Bestandteil ein. Stellen Sie dessen Gewicht ein und wählen Sie **Diese Zelle verwenden**. **Leeren** leert die Mischung. **Schwelle zuweisen** verwendet die Zelle für Tiefwasser, Flachwasser, Strand, niedriges Land oder Hangfels. **Schwellen leeren** entfernt diese Zuordnungen.

Schwellenwerkzeuge verteilen Oberflächen nach Höhe. **Schwellenansicht anzeigen** zeigt die Verteilung; **Malbild aus Schwellen aktualisieren** übernimmt sie in die Arbeitskopie. Die Mischoption erhält einen Übergang zu vorhandenen Materialien.

**Kopie zurücksetzen** verwirft nicht angewendete Bemalung. **Ansicht aktualisieren** erneuert die Anzeige. Wenden Sie die Bemalung an oder schließen Sie die Fenster, bevor Sie dasselbe Projekt anderweitig grundlegend ändern.
