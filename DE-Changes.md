# Neuerungen in Version 46.212

Anno1800IslandTool **46.212**

[Français](FR-Changes) · [English](EN-Changes) · [Deutsch](DE-Changes)

[← Home](DE-Home)

## Aktuelle Version: 46.212

Die neueste Kompilierung trägt weiterhin die Nummer **46.212**, einschließlich der neuesten Korrekturen. Sie enthält die neue World-Machine-Vorlage, französische/englische/deutsche Übersetzungen und die Korrektur des Regionsnamenexports: `texts_*.xml`-Dateien werden jetzt erzeugt und mit denen eines vorhandenen Mods zusammengeführt. `assets.xml` enthält weiterhin keine anfängliche XML-Deklaration.

Die folgenden Nummern beziehen sich auf frühere Veröffentlichungen, nicht auf die aktuelle Version.

## Versionen 46.189 bis 46.191

- **46.189**: seitlicher Knopf zum Öffnen der beim Programm mitgelieferten World-Machine-Vorlage.
- **46.190**: GLB-Importknopf unter dem Vorlagenknopf; leere Grundlage, Inselname aus dem Dateinamen, Größe und Biom aus PNG-Metadaten, Konsistenzprüfung und vollständiger Import.
- **46.191**: keine JSON-Datei mehr neben der GLB-Datei. Metadaten werden weiterhin automatisch gelesen und angewendet.

Siehe [Eine Insel aus World Machine erstellen](DE-WorldMachine) für den aktuellen Ablauf.

## Übernommene Verbesserungen aus 46.187



Diese Ausgabe vereint die jüngsten Verbesserungen des Editors ohne Testzusatz.

- Einheitliche Werkstatt: seitliche Navigation und integrierte Arbeitsbereiche, Werkzeugsymbole und passende Einstellungen für das aktive Werkzeug.
- Navigation: Zoom zum Mauszeiger in Gelände-, Material- und 2D-Ansichten; erneuter Werkzeugklick deaktiviert es; Kategorienwechsel kehrt zur Navigation zurück.
- Materialien: überarbeitete manuelle Bemalung in 3D und 2D, geländebezogenes Pinselziel, lesbare technische Farben und unterscheidbare Unterwasserflächen.
- 2D-Karte: Auswahl und Anzeige von Spawn-Bereichen, Rechtecke mit zwei Klicks, gemeinsames Verschieben, Objektnamen und Entfernung der Ressourcentabelle.
- Ressourcen: Minen, Lehm und Öl werden beim Platzieren direkt ins Projekt übernommen. Neue Minenkürzel für Zoom, Drehung und Abstand.
- Dekorationen: Wasserkategorie, Wasserfälle mit statischer Vorschau, Eis und Arktisobjekte, einstellbarer Höhenversatz.
- Reaktionsfähigkeit: Wiederverwendung von Daten zwischen Arbeitsbereichen, Aktualisierung nach Änderungen und Fortschrittsanzeigen.
- World Machine: Vorbereitung von Rohpaketen, konsistenter vollständiger Import, Biom und interner Name, inselspezifische Materialdateien; Korrekturen von Gelände und Färbung bei verschiedenen Sichtweiten.
- Zuverlässigkeit: Absturzberichte im Programmordner und Projektwiederherstellung, wenn verfügbar.
- Sprachen: ergänzte französische, englische und deutsche Texte.

Nach Änderungen die ZIP speichern. Wasserfallplatzierung verwendet eine Orientierungshilfe im Editor; den endgültigen Effekt im Spiel prüfen.


## Neuerungen

Dieses Update vervollständigt französische, englische und deutsche Übersetzungen, ersetzt die World-Machine-Vorlage und beschreibt 16-Bit-Relief, Meeresspiegel, neue Regionen, 2D-Karten und Seerouten.

[Regionen und Navigation](DE-Regions) · [World-Machine-Import](DE-WorldMachine)


## Kartensteuerung und Navigation — 46.212

Die 3D-Weltkarte verwendet die Editor-Steuerung: **rechte Maustaste ziehen zum Drehen**, **mittlere Maustaste ziehen zum Verschieben** und **Mausrad zum Zoomen**. Linksklick platziert oder verschiebt das Kontor.

Auf der 2D-Karte zoomen Sie mit dem Mausrad oder **+ / −** bis auf 800 %. Mit gedrückter mittlerer Maustaste verschieben Sie die vergrößerte Ansicht. **Gesamte Karte anzeigen** stellt die Übersicht wieder her. Inseln lassen sich bei jeder Zoomstufe verschieben.

**Schiffsstartpunkt platzieren** aktiviert die manuelle Platzierung: Klicken Sie in einen freien Meeresbereich. Die blaue Markierung zeigt den Punkt der Kartenvorlage; **Escape** bricht die Platzierung ab. **Startpunkt automatisch wählen** entfernt die manuelle Auswahl und sucht eine freie Position. Diese Befehle erzeugen keine Schiffe und legen nicht sämtliche Ankunftspunkte bei Regionswechseln fest.

Die Liste **Ziel** und die Auswahl **Ausfahrt** bestimmen den Ausfahrtsrand zur jeweiligen Region. **Automatische Ausfahrten** stellt die vorgeschlagenen Richtungen wieder her.

Expeditions- und Freischaltmarkierungen gelten nicht mehr als physische Kontore. Vor dem Export müssen alle erkannten Regionen eine gültige Verbindung haben. Ist eine Platzierung tatsächlich unmöglich, bleiben gültige Routen sichtbar und das blockierte Ziel wird angegeben. Es wird keine Route durch Land oder andere Kontore exportiert, um den Fehler zu umgehen.
