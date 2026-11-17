# Neuerungen in Version 46.221

Anno1800IslandTool **46.221**

[Français](FR-Changes) · [English](EN-Changes) · [Deutsch](DE-Changes)

[← Home](DE-Home)

## Aktuelle Version: 46.221

Die neueste Kompilierung trägt weiterhin die Nummer **46.221**, einschließlich der neuesten Korrekturen. Sie enthält die neue World-Machine-Vorlage, französische/englische/deutsche Übersetzungen und die Korrektur des Regionsnamenexports: `texts_*.xml`-Dateien werden jetzt erzeugt und mit denen eines vorhandenen Mods zusammengeführt. `assets.xml` enthält weiterhin keine anfängliche XML-Deklaration.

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


## Kamera beim Bearbeiten — 46.213

Beim ersten Laden wird die Insel eingerahmt. Danach bleiben beim Anwenden eines Küstenbereichs, beim Ändern des Reliefs, beim Platzieren von Ressourcen, Bäumen oder Dekorationen und beim Neuaufbau der Geometrie Position, Ausrichtung und Zoom erhalten. Verwenden Sie **Einpassen**, **Isometrisch** oder **Oben**, um den Bildausschnitt zu ändern.

## Eine Seeroute bearbeiten — 46.213

Eine fehlerhafte Route erscheint als **rote gestrichelte Linie**. Diese zeigt den zu korrigierenden Verlauf, keine befahrbare Route: Solange der Fehler besteht, kann sie durch ein Hindernis verlaufen. Andere Routen bleiben sichtbar.

1. Klicken Sie auf die rote Linie oder wählen Sie deren Ziel in der Liste.
2. Klicken Sie auf **Ausgewählte Route bearbeiten**. In diesem Modus verschieben Klicks das Kontor nicht mehr.
3. Klicken Sie ins Meer, um Wegpunkte vom Start zum Ziel hinzuzufügen. Ziehen Sie einen nummerierten Wegpunkt, um ihn zu verschieben.
4. **Letzten Wegpunkt entfernen** nimmt den letzten Punkt zurück. **Automatische Route wiederherstellen** entfernt die Wegpunkte dieses Ziels.
5. Drücken Sie **Escape** oder klicken Sie erneut auf die Bearbeitungsschaltfläche, um den Modus zu verlassen.

Das Programm berechnet die Verbindungen zwischen den Wegpunkten, Hin- und Rückwege sowie die Reisezeit neu. Wegpunkte bleiben im Projekt gespeichert und werden beim Export verwendet. Alle Routen müssen vor dem Export gültig sein; Land und andere Kontore bleiben Hindernisse. Ist der Zugang zum Kontor selbst blockiert, verschieben oder drehen Sie das Kontor.


## Einen bestimmten Wegpunkt auswählen und löschen — 46.214

Die Bearbeitung ist für **gültige und fehlerhafte Routen** verfügbar. Wählen Sie eine Route durch Anklicken ihrer Linie oder ihres Ziels aus und aktivieren Sie **Ausgewählte Route bearbeiten**.

Klicken Sie auf einen nummerierten Wegpunkt: Er wird **orange** und seine Nummer erscheint im Bedienfeld. Der Klick wählt ihn aus, ohne seine Position zu ändern. Anschließend können Sie ihn ziehen oder auf **Ausgewählten Wegpunkt löschen** klicken. Die Taste **Entf** hat dieselbe Wirkung, wenn die Karte im Bearbeitungsmodus den Fokus hat. Nur dieser Wegpunkt wird gelöscht; vorherige und folgende Punkte bleiben unverändert und die Route wird neu berechnet.

**Letzten Wegpunkt entfernen** bleibt zum schnellen Rückgängigmachen einer Ergänzung verfügbar. **Automatische Route wiederherstellen** entfernt alle benutzerdefinierten Wegpunkte des gewählten Ziels. Die beiden Kontore an den Enden sind keine löschbaren Wegpunkte. Geänderte Routen werden weiterhin auf sichere Navigation geprüft.


## Automatisch erzeugte Routenpunkte bearbeiten — 46.215

Wählen Sie eine Route und aktivieren Sie die Routenbearbeitung: Die Punkte des automatisch erzeugten Verlaufs werden zu nummerierten, bearbeitbaren Punkten. Klicken Sie auf einen Punkt, um ihn auszuwählen, ziehen Sie ihn zum Verschieben oder löschen Sie den ausgewählten Punkt über die entsprechende Schaltfläche (**Entf** funktioniert ebenfalls, wenn die Karte den Fokus hat). Dies gilt auch für bereits gültige Routen. Die Kontore am Start und Ziel bleiben fest.

Beim Wiederherstellen der automatischen Route wird der ursprüngliche Verlauf neu berechnet; im Bearbeitungsmodus bleiben seine Punkte bearbeitbar. Nach dem Löschen oder Verschieben eines Punkts berechnet das Programm den Verlauf zwischen den verbleibenden Punkten neu. Ein Umweg kann weiterhin erforderlich sein, um Land oder ein anderes Kontor zu umgehen.


## Einen Punkt zwischen vorhandenen Punkten einfügen — 46.216

Wählen Sie eine Route und aktivieren Sie die Routenbearbeitung. Klicken Sie anschließend auf einen Routenabschnitt zwischen zwei nummerierten Punkten. Der neue Punkt wird zwischen seinen Nachbarn eingefügt, sofort ausgewählt und kann direkt verschoben werden. Die folgenden Punkte werden neu nummeriert, ohne ihre Reihenfolge zu ändern.

Dies funktioniert mit automatisch erzeugten und manuell hinzugefügten Punkten sowie mit dem roten Verlauf einer fehlerhaften Route. Berechnete Umwege zwischen den Punkten werden berücksichtigt. Ein Klick auf einen vorhandenen Punkt wählt ihn aus; ein Klick außerhalb der Route fügt weiterhin einen Punkt am Ende hinzu. Nach dem Einfügen werden die Routen unter Beibehaltung der Hindernisprüfung neu berechnet.


## Routenänderungen rückgängig machen und wiederholen — 46.217

Im Routenbearbeitungsmodus machen Sie mit **Strg+Z** eine Änderung rückgängig und stellen sie mit **Strg+Y** wieder her. Dies umfasst das Anhängen und Einfügen von Punkten, das Verschieben und Löschen sowie das Entfernen des letzten Punkts und das Wiederherstellen der automatischen Route. Ein vollständiger Ziehvorgang zählt als eine Aktion. Das bloße Auswählen eines Punkts erzeugt keinen Verlaufseintrag.

Der Verlauf umfasst Änderungen an den verschiedenen Routen im Fenster und wechselt zum betroffenen Ziel. Eine neue Änderung nach dem Rückgängigmachen löscht die wiederholbaren Aktionen. Bis zu 100 Aktionen bleiben im Speicher; der Verlauf wird nicht im Projekt gespeichert und beim Auswählen einer anderen gespeicherten Region zurückgesetzt. Nach dem Rückgängigmachen oder Wiederholen werden die Routen neu berechnet. In Textfeldern behalten Strg+Z und Strg+Y ihre Funktion für die Textbearbeitung.


## Kartenvorgänge im Exportprotokoll unterscheiden — 46.218

Das Protokoll unterscheidet jetzt **„Karte der benutzerdefinierten Region wird erstellt: [Name]“** und **„Spielkarte wird für Inseln der Größe 768 angepasst: [Datei]“**. Bei einer benutzerdefinierten Region erscheint deren Name anstelle des technischen Containerdateinamens aus dem Spiel, der zum Erstellen ihrer unabhängigen Karte verwendet wird.

Um nur eine große Insel unterhalb der Größe 768 zu den Inselpools des Spiels hinzuzufügen, wählen Sie eine Spielregion als Ziel. Dieser Export löst keine Kartenanpassung aus. Das Kontrollkästchen für die Vorschau angepasster Karten betrifft die Anpassung für 768; für eine benutzerdefinierte Region verwenden Sie die 2D-Inselansicht im Erstellungsfenster.


## Ankunftspunkt an der Zielregion verschieben — 46.219

Wählen Sie die Route und aktivieren Sie die Bearbeitung. Ziehen Sie dann die grüne Markierung **Ankunft** am Endpunkt in der zweiten Region. Bei Auswahl wird sie orange. Sie verschieben den Routenendpunkt, ohne das Kontor oder andere Verbindungen dieser Region zu verändern.

Die neue Position gilt als Ankunft der Hinfahrt und als Start der Rückfahrt. Sie wird im Projekt gespeichert und beim Export verwendet. **Strg+Z / Strg+Y** machen die Verschiebung rückgängig oder stellen sie wieder her. Das Wiederherstellen der automatischen Route setzt auch die Ankunft auf ihre ursprüngliche Position zurück. Der Ankunftspunkt kann verschoben, aber nicht gelöscht werden. Halten Sie ihn auf See auf der befahrbaren Seite des Kontors: Hindernisse werden weiterhin geprüft. Eine ungültige Position färbt die Route rot und verhindert ihren Export.


## Abfahrt verschieben, ohne das Kontor zu bewegen — 46.220

Wählen Sie eine Route, aktivieren Sie die Bearbeitung und ziehen Sie die grüne Markierung **Abfahrt** auf der Seite der erstellten Region. Bei Auswahl wird sie orange. Jede Route besitzt einen eigenen Abfahrtspunkt: Seine Verschiebung verändert weder das Kontor noch die Endpunkte anderer Routen.

Diese Position gilt als Start der Hinfahrt und als Ankunft der Rückfahrt. Sie wird im Projekt gespeichert und beim Export verwendet. **Strg+Z / Strg+Y** machen die Verschiebung rückgängig oder stellen sie wieder her; ein vollständiger Ziehvorgang zählt als eine Aktion. Das Wiederherstellen der automatischen Route setzt beide Endpunkte und die automatischen Punkte zurück. Abfahrt und Ankunft können verschoben, aber nicht gelöscht werden. Halten Sie sie auf See auf der befahrbaren Seite der Kontore: Hindernisse werden weiterhin geprüft.


## World-Machine-Template und Relief — 46.221

Das mitgelieferte Template enthält nun sekundäre Grate, breitere Schluchten und Relief auf abgerundeten Gipfeln. Importieren Sie die **rohe GLB-Datei** zusammen mit `<Name>_weights.png` und `<Name>_relief.png` aus **demselben Export** im selben Ordner. Das Relief verwendet lineare 16-Bit-Graustufen. Beim Import werden die Dateien neu gelesen und das vorbereitete Paket neu erstellt; beim Öffnen eines älteren Projekts bleiben dessen gespeicherte Quellen und Änderungen bewusst erhalten.

Die Höhen sind absolut: `q × 460,8 / 65535 − seaLevel`, ohne Normalisierung oder vertikale Skalierung. Entfernte Netze und Höhenseiten werden entsprechend ihrer Auflösung gefiltert, wodurch feine Details in der Entfernung abgeschwächt werden können. Die Filterung bleibt in dieser Version unverändert. Die Regenerierung erhält Netzänderungen relativ zum Referenzrelief, statt das rohe Relief beim Export erneut zu importieren. Ein erneuter Inselimport beginnt einen neuen Import und sollte nicht zur Aktualisierung eines bereits bearbeiteten Projekts verwendet werden.
