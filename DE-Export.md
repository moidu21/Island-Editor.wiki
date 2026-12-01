# Speichern und exportieren

Anno1800IslandTool **46.273**

[Français](FR-Export) · [English](EN-Export) · [Deutsch](DE-Export)

**ZIP speichern** erhält ein bearbeitbares Projekt. **Für das Spiel exportieren** erstellt einen Mod nur mit benötigten Spieldateien: Vorlagen, GLBs und andere Arbeitsdateien werden ausgeschlossen. `IslandEditor`-Daten werden aus der exportierten `modinfo.json` entfernt; `assets.xml` wird ohne anfängliche XML-Deklaration geschrieben.

## Ziel

Wählen Sie **Neuer Mod**, **Zu einem Mod-Ordner hinzufügen** oder **Zu einem Mod-ZIP hinzufügen**. Der gewählte Modus erscheint grün. Vor dem Zusammenführen wird der bestehende Mod gesichert; andere Dateien und Angaben bleiben erhalten. Bei neuen Regionen unterscheidet die Benennung Inseln und Sitzungen; die Mod-Informationen verwenden die Kategorie `Islands/Session`.

Die GUID muss positiv, frei und innerhalb Ihres reservierten Bereichs sein. Beispiel: `2122389000` hat zehn Stellen; `21223890000` hat elf und überschreitet `2147483647`. Auch zusätzliche Regionskennungen müssen frei sein. Der Editor kann die Reservierung Ihres Community-Bereichs nicht bestätigen.

## Pools und große Inseln

Damit eine Insel an der Zufallsauswahl teilnimmt, tragen Sie sie in den Pool für ihre Größe und ihr Biom ein. Für passende Plätze kann das Spiel Inseln der Klassen **Small**, **Medium** und **Large** ziehen. Die Aufnahme in den Pool garantiert noch keine bestimmte Insel.

Eine **768 Felder** große Insel nutzt den gemeinsamen Pool ihrer Größe und ihres Bioms. Legen Sie in einer eigenen Region einen 768er-Platz für die Auswahl aus kompatiblen Mods an. Wählen Sie eine feste Insel, wenn Ihre Kreation sicher erscheinen soll. Beim Export einer 768er-Insel bleiben die Karten des Grundspiels erhalten.

Für eine **große Arktisinsel** bereitet der Export quadratische Kartenvarianten für **Die Passage** mit einem großen Inselplatz vor. Bei einem neuen Spiel kann die Auswahl unterschiedlich ausfallen. Das Festland liegt wie auf der Originalkarte oben links. Die Inuit, Nate und alle vier Gasplateaus sind vorhanden. Ihre Positionen richten sich nach der Kartenvariante.

## Fortschritt

Nicht blockierende Warnungen verhindern die Moduswahl nicht. Das Protokoll zeigt den Exportfortschritt; beheben Sie blockierende Fehler vor einem neuen Versuch. Während der Weltkartenvorbereitung bleibt ein Wartebereich sichtbar. Nach erfolgreichem Export eines neuen Mods öffnet sich das ZIP automatisch. Neue Anordnungen und Sitzungen erfordern ein neues Spiel.
