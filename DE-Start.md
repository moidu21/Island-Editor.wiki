# Erste Schritte

[Français](FR-Start) · [English](EN-Start) · [Deutsch](DE-Start)

[← Inhalt](DE-Home)

Diese Anleitung beschreibt Anno1800IslandTool **46.273**, vom Öffnen einer Insel bis zum Export für das Spiel.

## Installation und Sprache

Entpacken Sie unter Windows x64 das **gesamte ZIP-Archiv** in einen Ordner und öffnen Sie `Anno1800IslandTool.UI.exe`. Ist **.NET Desktop Runtime 8 (x64)** vorhanden, erscheint direkt die Sprachauswahl. Wenn der Startdialog erscheint, lädt **Herunterladen und installieren** das signierte Installationsprogramm von Microsoft. Nach der Installation öffnet sich der Editor. **Schließen** beendet den Startvorgang. Falls Windows einen Neustart verlangt, öffnen Sie den Editor anschließend erneut.

Wählen Sie **Français**, **English**, **Deutsch** oder **Auto OS**. Die 3D-Ansicht verwendet Direct3D 11.

## Eine World-Machine-Insel erstellen

Zum Bearbeiten einer bestehenden Insel dem folgenden Ablauf folgen. Für eine neue World-Machine-Insel direkt den seitlichen Knopf **World-Machine-Insel importieren** verwenden; keine Ausgangsinsel öffnen. `Template_Iles_Anno_1800.tmd` und `WorldMachineEmptyBase.zip` beim Programm belassen. Siehe [World Machine](DE-WorldMachine).

## Eine Insel öffnen

| Schaltfläche | Zweck |
| --- | --- |
| Insel aus dem Spiel öffnen | Eine Insel in den Archiven der Spielinstallation suchen. |
| Durchsuchen… | Bei Bedarf den Spielordner auswählen. |
| Inseln suchen | Den Katalog für den ausgewählten Ordner erneut laden. |
| Ausgewählte Insel öffnen | Die ausgewählte Insel vorbereiten und laden. |
| Extrahierte Insel interpretieren | Bereits extrahierte Inseldateien öffnen. |
| ZIP-Archiv öffnen | Ein exportiertes Projekt fortsetzen oder ein passendes Inselarchiv öffnen. Eine kompilierte Insel wird zuerst umgewandelt. |

Das Suchfeld filtert die Inselliste. Das Protokoll zeigt den laufenden Arbeitsschritt. Für die Inselsuche und das natürliche Geländeaussehen muss nicht das gesamte Spiel entpackt werden.

## Ein erster Arbeitsablauf

1. Öffnen Sie eine Insel als Ausgangsprojekt.
2. Bearbeiten oder importieren Sie das Gelände im **Gelände und Objekte**.
3. Wählen Sie das Biom und prüfen Sie die Inselfläche.
4. Bestätigen Sie das Gelände.
5. Unter **Materialien** bei Bedarf malen und **Auf Projekt anwenden** wählen. Gewünschte World-Machine-Gewichte beibehalten.
6. Fügen Sie bebaubare Küsten und benötigte Objekte hinzu.
7. Prüfen Sie die Vorschau und exportieren Sie ein Arbeits-ZIP.
8. Mit **Für das Spiel exportieren** erstellen Sie die Dateien für das Spiel.

Ein OBJ-Import ersetzt das Gelände im geöffneten Projekt. Er öffnet kein vollständiges Inselprojekt. Materialien aus der 3D-Datei werden nicht übernommen.

## Drei unterschiedliche Schritte

- **Vorschau** zeigt ein Ergebnis oder eine noch nicht übernommene Platzierung.
- **Anwenden / Bestätigen** übernimmt Änderungen in das geöffnete Projekt.
- **Exportieren** schreibt Dateien auf die Festplatte, um die Arbeit zu sichern oder im Spiel zu verwenden.

Anwenden ersetzt den Export nicht. Bereits angewendete Vorgänge, etwa eine hinzugefügte Küste, werden durch das Schließen einer Ansicht nicht rückgängig gemacht.

## Spielordner und Inselkatalog

Steam- oder Ubisoft-Installationen werden beim ersten Start automatisch erkannt. Wird das Spiel nicht gefunden, wählen Sie den Spielordner manuell. Die Vorbereitung lädt Ressourcen für Dekorationen, Minen, Texturen und die Weltkarte. Spätere Starts verwenden den Cache.

Die Inselpfade werden während der ersten Ressourcenvorbereitung erfasst. Beim Öffnen der Spielinselauswahl erscheint die Liste automatisch. Der Katalog wird auf dem Datenträger gespeichert und wiederverwendet, solange sich die Spielarchive nicht ändern. Die vollständigen Inseldateien werden erst nach der Auswahl einer Insel extrahiert.

Die Spalten **Küsten** und **Baubestand** helfen bei der Inselwahl. Die Küstenangabe zeigt Bereiche für ein Kontor. Zur ursprünglichen Bebauung gehören auch Gebäude für Aufgaben und Drittparteien. Prüfen Sie vor dem Export die Küste Ihrer Kopie.

[Regionen und Navigation](DE-Regions) · [World-Machine-Import](DE-WorldMachine)
