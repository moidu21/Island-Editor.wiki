# Regionen und Navigation

Anno1800IslandTool **46.220**

Wählen Sie beim Export **Region erstellen / auswählen**. Die Region ist von Basissitzungen unabhängig und übernimmt deren Quests nicht. Wählen Sie einen Namen, freie GUIDs, einen Seed und eine quadratische Karte mit 2048, 2304, 2560, 2816 oder 3072 Seitenlänge.

## 3D-Weltkarte

Der Editor stellt die Karte dar. Klicken Sie zum Platzieren des Kontors, verschieben Sie es bei Bedarf erneut und passen Sie die Drehung an. Verschieben, Zoomen und Zentrieren helfen bei der Kontrolle. Warten Sie das Laden ab, bevor Sie die Region platzieren.

Mod-Sitzungen werden bei jeder Vorbereitung in unterstützten Ordnern gesucht: im `mods`-Ordner des Spiels, im Anno-1800-Ordner unter Dokumente und in öffentlichen `mod.io/4169/mods`-Downloads. Die Anzahl ist nicht auf vier begrenzt. Bedingte, unvollständige oder nicht unterstützte Definitionen können Warnungen auslösen: Prüfen Sie die erkannten Ziele.

## 2D-Karte

Öffnen Sie die 2D-Ansicht, um Inselpositionen zu prüfen und zu ändern. Small, medium und large verwenden eigene Abmessungen; eine große Insel entspricht nicht automatisch einer 768er-Insel. Eine Anordnung unterstützt höchstens einen 768er-Platz.

Verschieben Sie Inseln, entfernen Sie Plätze und fügen Sie passende Mod-Inseln an festen Positionen hinzu. Die Position ist fest, nicht festgelegte Ressourcen und Fruchtbarkeiten bleiben zufällig. Die Händlerauswahl zeigt Namen: Wählen Sie einen Händler, klicken Sie auf **Hinzufügen** und wiederholen Sie dies für weitere Händler. Verschieben Sie anschließend deren Inseln auf der Karte. Auch Pirateninseln lassen sich hinzufügen. Manche Figuren erfordern DLC; Prüfungen melden Duplikate und ungültige Positionen.

Schiffsstartpunkte und Ausfahrten werden automatisch vorgeschlagen und lassen sich ändern. Native Ausfahrten entsprechen Richtungen: Mehrere Ziele können dieselbe Ausfahrt teilen. Die Ansicht garantiert keine eigene native Ausfahrt für jede Region.

## Seerouten

Der Editor sucht kurze Seewege, ohne Vanilla-Routen vorzuschreiben. Kontinente und andere Kontore sind Hindernisse; nur Start- und Zielkontor dienen als Zugang. Routen erreichen die Wasserseite; Hin- und Rückwege sind leicht getrennt. Reisezeiten basieren auf Entfernungen und Vanilla-Referenzen; die tatsächliche Reise hängt auch vom Spiel und Schiff ab. Verschieben Sie Positionen, für die kein gültiger Weg existiert.

Speichern Sie das Projekt vor dem Export. Neue Regionen und Anordnungen erfordern ein neues Spiel.


## Kartensteuerung und Navigation — 46.212

Die 3D-Weltkarte verwendet die Editor-Steuerung: **rechte Maustaste ziehen zum Drehen**, **mittlere Maustaste ziehen zum Verschieben** und **Mausrad zum Zoomen**. Linksklick platziert oder verschiebt das Kontor.

Auf der 2D-Karte zoomen Sie mit dem Mausrad oder **+ / −** bis auf 800 %. Mit gedrückter mittlerer Maustaste verschieben Sie die vergrößerte Ansicht. **Gesamte Karte anzeigen** stellt die Übersicht wieder her. Inseln lassen sich bei jeder Zoomstufe verschieben.

**Schiffsstartpunkt platzieren** aktiviert die manuelle Platzierung: Klicken Sie in einen freien Meeresbereich. Die blaue Markierung zeigt den Punkt der Kartenvorlage; **Escape** bricht die Platzierung ab. **Startpunkt automatisch wählen** entfernt die manuelle Auswahl und sucht eine freie Position. Diese Befehle erzeugen keine Schiffe und legen nicht sämtliche Ankunftspunkte bei Regionswechseln fest.

Die Liste **Ziel** und die Auswahl **Ausfahrt** bestimmen den Ausfahrtsrand zur jeweiligen Region. **Automatische Ausfahrten** stellt die vorgeschlagenen Richtungen wieder her.

Expeditions- und Freischaltmarkierungen gelten nicht mehr als physische Kontore. Vor dem Export müssen alle erkannten Regionen eine gültige Verbindung haben. Ist eine Platzierung tatsächlich unmöglich, bleiben gültige Routen sichtbar und das blockierte Ziel wird angegeben. Es wird keine Route durch Land oder andere Kontore exportiert, um den Fehler zu umgehen.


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


## Ankunftspunkt an der Zielregion verschieben — 46.219

Wählen Sie die Route und aktivieren Sie die Bearbeitung. Ziehen Sie dann die grüne Markierung **Ankunft** am Endpunkt in der zweiten Region. Bei Auswahl wird sie orange. Sie verschieben den Routenendpunkt, ohne das Kontor oder andere Verbindungen dieser Region zu verändern.

Die neue Position gilt als Ankunft der Hinfahrt und als Start der Rückfahrt. Sie wird im Projekt gespeichert und beim Export verwendet. **Strg+Z / Strg+Y** machen die Verschiebung rückgängig oder stellen sie wieder her. Das Wiederherstellen der automatischen Route setzt auch die Ankunft auf ihre ursprüngliche Position zurück. Der Ankunftspunkt kann verschoben, aber nicht gelöscht werden. Halten Sie ihn auf See auf der befahrbaren Seite des Kontors: Hindernisse werden weiterhin geprüft. Eine ungültige Position färbt die Route rot und verhindert ihren Export.


## Abfahrt verschieben, ohne das Kontor zu bewegen — 46.220

Wählen Sie eine Route, aktivieren Sie die Bearbeitung und ziehen Sie die grüne Markierung **Abfahrt** auf der Seite der erstellten Region. Bei Auswahl wird sie orange. Jede Route besitzt einen eigenen Abfahrtspunkt: Seine Verschiebung verändert weder das Kontor noch die Endpunkte anderer Routen.

Diese Position gilt als Start der Hinfahrt und als Ankunft der Rückfahrt. Sie wird im Projekt gespeichert und beim Export verwendet. **Strg+Z / Strg+Y** machen die Verschiebung rückgängig oder stellen sie wieder her; ein vollständiger Ziehvorgang zählt als eine Aktion. Das Wiederherstellen der automatischen Route setzt beide Endpunkte und die automatischen Punkte zurück. Abfahrt und Ankunft können verschoben, aber nicht gelöscht werden. Halten Sie sie auf See auf der befahrbaren Seite der Kontore: Hindernisse werden weiterhin geprüft.
