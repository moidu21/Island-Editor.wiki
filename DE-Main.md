# Hauptfenster

[Français](FR-Main) · [English](EN-Main) · [Deutsch](DE-Main)

[← Inhalt](DE-Home)

Das Hauptfenster enthält die Zugänge zu den Editoren und die Projektübersicht. Ziehen Sie die Trennlinie unter dem Protokoll, um dessen Höhe zu ändern.

## Hauptschaltflächen

| Schaltfläche | Zweck |
| --- | --- |
| Insel aus dem Spiel öffnen | Eine Insel aus der Spielinstallation auswählen. |
| ZIP-Archiv öffnen | Ein passendes Archiv laden oder die Arbeit fortsetzen. |
| GPU-3D-Geländeeditor | Gelände und Inselfläche bearbeiten sowie Objekte platzieren. |
| Materialeditor | Gras, Felsen, Sand und andere Oberflächen malen. |
| 2D-Ansicht | Positionen und Punkte auf einer Karte anzeigen und verschieben. |
| Texte regenerieren | Beschreibungsdateien aus den Projektdaten aktualisieren. Dies exportiert das Projekt nicht. |
| ZIP exportieren | Ein bearbeitbares Arbeitsarchiv speichern. |
| Kompilierte Insel exportieren | Dateien im Spielformat vorbereiten. |

## Datentabellen

Diese Tabellen ergänzen die visuellen Werkzeuge. Für den Einstieg genügen meist die GPU-3D-Ansicht und der Materialeditor.

| Registerkarte | Funktionen |
| --- | --- |
| PropGrid (RD3D) | **Hinzufügen / Entfernen** verwaltet Dekorverweise und Instanzen. **Instanzen leeren** entfernt die Instanzliste. **PropGrid anwenden** übernimmt sie. |
| GroundObjects | Verwaltet Bodenobjekte und Vegetation. Hinzufügungen und Löschungen mit der zugehörigen Schaltfläche anwenden. |
| GameData objects | **Neu laden** liest das Projekt erneut. **Hinzufügen**, **Duplizieren** und **Entfernen** ändern die Liste; **GameData anwenden** übernimmt sie. |
| Slots | **Slot hinzufügen**, **Slot entfernen** und **Slots anwenden** verwalten besondere Standorte. |
| Zonen | Verwaltet den spielbaren Bereich, Zonen und Erscheinungspunkte. **Zonen anwenden** übernimmt die Daten. |
| Bearbeitung | Verwaltet internen Namen, Abmessungen und Projektverweise. **Metadaten anwenden** übernimmt Änderungen; **Felder neu laden** verwirft noch nicht angewendete Eingaben. |
| Rohtextbearbeitung | **Text anwenden** ersetzt den ausgewählten Abschnitt durch Ihre Eingabe. **Text neu laden** liest den aktuellen Stand. Ohne Kenntnis dieser Dateien ist hier keine Bearbeitung nötig. |

**Alles löschen und anwenden** entfernt die betroffenen PropGrid-Dekorationen, Bodenobjekte, GameData-Objekte und Slots. Es leert nicht nur die Anzeige.

## Größe und Biom

**MapSize** ist die Kartengröße. Eine Änderung kann die Inselfläche und vorhandene Küsten beeinflussen. Exportieren Sie vorher eine Sicherung und prüfen Sie danach Gelände und Küstenanzeige.

Wählen Sie Oberflächen bevorzugt unter **Insel → Materialset / Biom** in der GPU-3D-Ansicht. Ein anderes Materialset ändert allein weder die Regeln noch die Ressourcen der Spielsitzung.
