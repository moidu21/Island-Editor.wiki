# Erste Schritte

[Français](FR-Start) · [English](EN-Start) · [Deutsch](DE-Start)

[← Inhalt](DE-Home)

Diese Anleitung beschreibt Anno1800IslandTool **46.173**, vom Öffnen einer Insel bis zum Export für das Spiel.

## Installation und Sprache

Entpacken Sie das Programmarchiv in einen Ordner und starten Sie `Anno1800IslandTool.UI.exe`. Lassen Sie die übrigen Dateien des Archivs beim Programm. Beim Start wählen Sie **Français**, **English**, **Deutsch** oder die automatische Spracherkennung.

Der Editor läuft unter Windows. Die GPU-3D-Ansicht verwendet Direct3D 11. Bewahren Sie die ursprüngliche Insel auf und exportieren Sie Versuche unter unterschiedlichen Namen.

## Eine Insel öffnen

| Schaltfläche | Zweck |
| --- | --- |
| Insel aus dem Spiel öffnen | Eine Insel in den Archiven der Spielinstallation suchen. |
| Durchsuchen… | Bei Bedarf den Spielordner auswählen. |
| Inseln suchen | Die Liste verfügbarer Inseln erstellen. Der erste Durchlauf kann dauern. |
| Ausgewählte Insel öffnen | Die ausgewählte Insel vorbereiten und laden. |
| Extrahierte Insel interpretieren | Bereits extrahierte Inseldateien öffnen. |
| ZIP-Archiv öffnen | Ein exportiertes Projekt fortsetzen oder ein passendes Inselarchiv öffnen. Eine kompilierte Insel wird zuerst umgewandelt. |

Das Suchfeld filtert die Inselliste. Das Protokoll zeigt den laufenden Arbeitsschritt. Für die Inselsuche und das natürliche Geländeaussehen muss nicht das gesamte Spiel entpackt werden.

## Ein erster Arbeitsablauf

1. Öffnen Sie eine Insel als Ausgangsprojekt.
2. Bearbeiten oder importieren Sie das Gelände im **GPU-3D-Geländeeditor**.
3. Wählen Sie das Biom und prüfen Sie die Inselfläche.
4. Bestätigen Sie das Gelände.
5. Verwenden Sie im **Materialeditor** die Topologiebemalung und danach **Auf Projekt anwenden**.
6. Fügen Sie bebaubare Küsten und benötigte Objekte hinzu.
7. Prüfen Sie die Vorschau und exportieren Sie ein Arbeits-ZIP.
8. Mit **Kompilierte Insel exportieren** erstellen Sie die Dateien für das Spiel.

Ein OBJ-Import ersetzt das Gelände im geöffneten Projekt. Er öffnet kein vollständiges Inselprojekt. Materialien aus der 3D-Datei werden nicht übernommen.

## Drei unterschiedliche Schritte

- **Vorschau** zeigt ein Ergebnis oder eine noch nicht übernommene Platzierung.
- **Anwenden / Bestätigen** übernimmt Änderungen in das geöffnete Projekt.
- **Exportieren** schreibt Dateien auf die Festplatte, um die Arbeit zu sichern oder im Spiel zu verwenden.

Anwenden ersetzt den Export nicht. Bereits angewendete Vorgänge, etwa eine hinzugefügte Küste, werden durch das Schließen einer Ansicht nicht rückgängig gemacht.
