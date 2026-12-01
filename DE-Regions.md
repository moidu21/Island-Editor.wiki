# Regionen und Navigation

Anno1800IslandTool **46.273**

[Français](FR-Regions) · [English](EN-Regions) · [Deutsch](DE-Regions)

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

## Kartensteuerung und Navigation
Die 3D-Weltkarte verwendet die Editor-Steuerung: **rechte Maustaste ziehen zum Drehen**, **mittlere Maustaste ziehen zum Verschieben** und **Mausrad zum Zoomen**. Linksklick platziert oder verschiebt das Kontor.

Auf der 2D-Karte zoomen Sie mit dem Mausrad oder **+ / −** bis auf 800 %. Mit gedrückter mittlerer Maustaste verschieben Sie die vergrößerte Ansicht. **Gesamte Karte anzeigen** stellt die Übersicht wieder her. Inseln lassen sich bei jeder Zoomstufe verschieben.

**Schiffsstartpunkt platzieren** aktiviert die manuelle Platzierung: Klicken Sie in einen freien Meeresbereich. Die blaue Markierung zeigt den Punkt der Kartenvorlage; **Escape** bricht die Platzierung ab. **Startpunkt automatisch wählen** entfernt die manuelle Auswahl und sucht eine freie Position. Diese Befehle erzeugen keine Schiffe und legen nicht sämtliche Ankunftspunkte bei Regionswechseln fest.

Die Liste **Ziel** und die Auswahl **Ausfahrt** bestimmen den Ausfahrtsrand zur jeweiligen Region. **Automatische Ausfahrten** stellt die vorgeschlagenen Richtungen wieder her.

Expeditions- und Freischaltmarkierungen gelten nicht als physische Kontore. Vor dem Export müssen alle erkannten Regionen eine gültige Verbindung haben. Ist eine Platzierung tatsächlich unmöglich, bleiben gültige Routen sichtbar und das blockierte Ziel wird angegeben. Es wird keine Route durch Land oder andere Kontore exportiert, um den Fehler zu umgehen.

## Routen und ihre Punkte bearbeiten

Gültige und fehlerhafte Routen sind bearbeitbar. Fehlerhafte Routen erscheinen **rot gestrichelt**: als zu korrigierende Vorschau, nicht als befahrbarer Weg. Andere Routen bleiben sichtbar.

1. Klicken Sie auf eine Route oder wählen Sie ihr Ziel und aktivieren Sie **Ausgewählte Route bearbeiten**. Klicks bearbeiten jetzt Routenpunkte, ohne das Kontor zu verschieben.
2. Automatische und manuelle Punkte sind nummeriert. Klicken Sie einen Punkt an, um ihn **orange** auszuwählen, und ziehen Sie ihn zum Verschieben.
3. Klicken Sie auf einen Abschnitt, um zwischen den Nachbarpunkten einen Punkt einzufügen. Ein Klick außerhalb der Route hängt einen Punkt an.
4. **Ausgewählten Wegpunkt löschen** oder **Entf** bei fokussierter Karte entfernt genau diesen Punkt. **Letzten Punkt entfernen** löscht den letzten Wegpunkt.
5. Ziehen Sie die grünen Markierungen **Abfahrt** und **Ankunft**, um die Endpunkte dieser Verbindung unabhängig von Kontoren und anderen Routen zu verschieben. Endpunkte können nicht gelöscht werden. Jede Position dient auch als entsprechender Endpunkt der Rückfahrt. Halten Sie sie im Meer auf der befahrbaren Seite des Kontors.
6. **Automatische Route wiederherstellen** setzt beide Endpunkte zurück und berechnet die automatischen Punkte neu. **Esc** oder die Bearbeitungsschaltfläche beendet den Modus.

Wege, Hin- und Rückspuren sowie Reisezeiten werden nach Änderungen neu berechnet. Punkte und Endpunkte werden im Projekt gespeichert und beim Export verwendet. Land und andere Kontore bleiben Hindernisse: Vor dem Export müssen alle Verbindungen gültig sein.

## Rückgängig machen und wiederholen

Im Bearbeitungsmodus macht **Strg+Z** Ergänzungen, Einfügungen, Verschiebungen, Löschungen und automatische Rücksetzungen rückgängig; **Strg+Y** wiederholt sie. Ein vollständiges Ziehen zählt als eine Aktion; eine Auswahl erzeugt keine. Der Verlauf verfolgt Änderungen mehrerer Routen und kehrt zum betreffenden Ziel zurück. Eine Änderung nach dem Rückgängigmachen löscht die Wiederholungsschritte. Bis zu 100 Aktionen bleiben im Speicher; sie werden nicht im Projekt gespeichert und beim Wechsel zu einer anderen gespeicherten Region gelöscht. In Textfeldern wirken die Tastenkürzel auf den Text.

In einer eigenen Region sucht der Editor für den Schiffsstart freies Wasser nahe dem Kartenrand und bevorzugt die Seeseite des Kontors. Wird eine manuelle Position abgelehnt, vergrößern Sie den Abstand zu den Inseln, halten Sie den Punkt in Randnähe oder wählen Sie die automatische Platzierung.

[Inselpools und Die Passage](DE-Export)
