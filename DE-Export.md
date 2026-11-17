# Speichern und exportieren

Anno1800IslandTool **46.218**

**ZIP speichern** erhält ein bearbeitbares Projekt. **Für das Spiel exportieren** erstellt einen Mod nur mit benötigten Spieldateien: Vorlagen, GLBs und andere Arbeitsdateien werden ausgeschlossen. `IslandEditor`-Daten werden aus der exportierten `modinfo.json` entfernt; `assets.xml` wird ohne anfängliche XML-Deklaration geschrieben.

## Ziel

Wählen Sie **Neuer Mod**, **Zu einem Mod-Ordner hinzufügen** oder **Zu einem Mod-ZIP hinzufügen**. Der gewählte Modus erscheint grün. Vor dem Zusammenführen wird der bestehende Mod gesichert; andere Dateien und Angaben bleiben erhalten. Bei neuen Regionen unterscheidet die Benennung Inseln und Sitzungen; die Mod-Informationen verwenden die Kategorie `Islands/Session`.

Die GUID muss positiv, frei und innerhalb Ihres reservierten Bereichs sein. Beispiel: `2122389000` hat zehn Stellen; `21223890000` hat elf und überschreitet `2147483647`. Auch zusätzliche Regionskennungen müssen frei sein. Der Editor kann die Reservierung Ihres Community-Bereichs nicht bestätigen.

## Pools und große Inseln

Der Zufallspool richtet sich nach der Inselgröße. **Spielregionen für 768er-Inseln anpassen** wirkt nur bei einer 768er-Insel, wenn die Anpassung noch nicht vorhanden ist. Andere Größen ändern die Abmessungen der Basisregionen nicht. Ohne Anpassung benötigt eine 768er-Insel geeignete Plätze, um erscheinen zu können.

Die 2D-Vorschau zeigt angepasste Varianten. Bearbeitbare Plätze lassen sich verschieben oder entfernen und Mod-Inseln fest platzieren. Geschützte Kartenelemente bleiben geschützt. Nicht festgelegte Ressourcen und Fruchtbarkeiten bleiben zufällig. Siehe [Regionen und Navigation](DE-Regions).

## Fortschritt

Nicht blockierende Warnungen verhindern die Moduswahl nicht. Das Protokoll zeigt den Exportfortschritt; beheben Sie blockierende Fehler vor einem neuen Versuch. Während der Weltkartenvorbereitung bleibt ein Wartebereich sichtbar. Nach erfolgreichem Export eines neuen Mods öffnet sich das ZIP automatisch. Neue Anordnungen und Sitzungen erfordern ein neues Spiel.


## Kartenvorgänge im Exportprotokoll unterscheiden — 46.218

Das Protokoll unterscheidet jetzt **„Karte der benutzerdefinierten Region wird erstellt: [Name]“** und **„Spielkarte wird für Inseln der Größe 768 angepasst: [Datei]“**. Bei einer benutzerdefinierten Region erscheint deren Name anstelle des technischen Containerdateinamens aus dem Spiel, der zum Erstellen ihrer unabhängigen Karte verwendet wird.

Um nur eine große Insel unterhalb der Größe 768 zu den Inselpools des Spiels hinzuzufügen, wählen Sie eine Spielregion als Ziel. Dieser Export löst keine Kartenanpassung aus. Das Kontrollkästchen für die Vorschau angepasster Karten betrifft die Anpassung für 768; für eine benutzerdefinierte Region verwenden Sie die 2D-Inselansicht im Erstellungsfenster.
