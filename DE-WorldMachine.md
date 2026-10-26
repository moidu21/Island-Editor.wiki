# Eine Insel aus World Machine erstellen

Anno1800IslandTool **46.191**

[Français](FR-WorldMachine) · [English](EN-WorldMachine) · [Deutsch](DE-WorldMachine)

[← Home](DE-Home)

## Vorlage öffnen

Links auf **World-Machine-Vorlage öffnen** klicken. Dafür muss keine Insel geöffnet sein. Der Knopf öffnet `Template_Iles_Anno_1800.tmd` neben der Programmdatei mit der für `.tmd` zugeordneten Anwendung. World Machine muss installiert sein. Fehlt die Dateizuordnung, die Vorlage direkt in World Machine öffnen.

Mit **Speichern unter** die ursprüngliche Vorlage erhalten, die Insel einstellen und **Final Build** ausführen.

## Zwei Dateien vorbereiten

Die beiden Exportdateien zusammen aufbewahren:

| Datei | Beispiel | Inhalt |
| --- | --- | --- |
| `<Name>.glb` | `MonIle.glb` | Geländegeometrie und eingebettete Bilder. |
| `<Name>_weights.png` | `MonIle_weights.png` | Materialgewichte sowie Metadaten für Größe und Biom. |

Die Dateien können neben Vorlage und Programm liegen. Der Dateidialog startet im Programmordner, erlaubt aber auch andere Ordner. Beim Umbenennen beide Dateinamen entsprechend anpassen.

## Ohne Ausgangsinsel importieren

1. **World-Machine-Insel importieren** direkt unter dem Vorlagenknopf anklicken.
2. Die GLB-Datei anhand ihres Namens auswählen. Die passende PNG-Datei wird im selben Ordner gesucht.
3. Bei einem geöffneten Projekt erscheint vor dem Ersetzen eine Warnung. Vorher speichern, wenn die bisherige Arbeit erhalten bleiben soll.
4. Das Ende der Verarbeitung abwarten. Die neue Insel wird getrennt vorbereitet und geprüft.
5. **Gelände und Objekte** öffnen, um Küsten, Ressourcen, Bäume und Dekorationen hinzuzufügen.
6. **ZIP speichern**, anschließend **Für das Spiel exportieren**. Siehe [Speichern und Exportieren](DE-Export).

Eine leere Grundlage von 192 m ist als `WorldMachineEmptyBase.zip` enthalten. Es muss keine Spielinsel geöffnet werden. Die Datei beim Programm belassen. Der Import passt die Grundlage an die GLB-Größe an und erstellt Geländedaten, Normalen, Farben und Masken neu. Objekte und Küsten einer früheren Insel werden nicht übernommen.

## Name, Größe und Biom automatisch übernehmen

Der interne Name folgt dem Dateinamen, beispielsweise **MonIle**. Leerzeichen, Akzente und vorherige Unterstriche bleiben erhalten. Einen Windows-kompatiblen Namen mit 1–64 Zeichen verwenden; reservierte Namen werden abgelehnt. Materialverweise und Materialdateien verwenden diesen Namen.

Der seitliche Importknopf übernimmt das PNG-Biom direkt: **Alte Welt**, **Neue Welt**, **Arktis** oder **Enbesa**. Unterstützte Größen: **192, 320, 384, 768 und 2040 m**. Die GLB-Abmessungen müssen bis auf Rundung mit der angegebenen Größe übereinstimmen.

Der Editor prüft beide Metadatenkopien in reservierten PNG-Pixeln. Eine gültige Kopie reicht; widersprüchliche gültige Kopien führen zu einem Fehler. Die reservierten Pixel werden vor der Gewichtskonvertierung aus der Arbeitskopie entfernt. Die Orientierung wird einmal korrigiert. GLB und PNG bleiben im Original unverändert.

**Version 46.191 erstellt keine JSON-Datei neben der GLB-Datei.** Eine solche Datei muss nicht vorbereitet werden. Die Metadaten werden im Projekt angewendet. JSON-Dateien früherer Versionen werden nicht automatisch gelöscht.

## Ergebnis kontrollieren

Der Meeresspiegel der Quelle liegt bei 20 m. Die Höhen werden ohne vertikale Streckung auf den Meeresspiegel von Anno verschoben. Ungeeignetes Gelände wird abgelehnt, nicht skaliert. Die Inselfläche folgt dem Land über Wasser mit Küstenrand; vollständig untergetauchte Inseln werden abgelehnt.

| Daten | Ergebnis |
| --- | --- |
| Gewichte | Verteilung der Biommaterialien: Gras, Fels, Sand oder Schnee und Eis. |
| Farben | Färbungen modulieren Anno-Materialien; keine exakte Wiedergabe der GLB-Darstellung. |
| Normalen | Geometrische Normalen bleiben erhalten; feine Details stammen aus Anno-Materialien. |
| Rauheit, Metall und Verdeckung | Quelldaten bleiben erhalten, werden aber nicht identisch im Gelände dargestellt. |

Bauflächen prüfen, Küsten anlegen und im Spiel testen. Topologiebemalung kann importierte Gewichte ersetzen; bei gewünschter Beibehaltung nicht erneut ausführen. Auch den exportierten Ordner `data` mit unveränderter Struktur in den Mod kopieren.

## Ältere Exporte und Fehler

Das frühere Paar GLB + `weights_raw.png` bleibt über seine Biommarkierungen unterstützt. Der Import unter **Gelände und Objekte → Projekt** ist weiterhin für vorbereitete Pakete und erweiterte GLBs verfügbar. Dieser Weg benötigt eine geöffnete Insel und bietet eigene Namens- und Biomeinstellungen.

Bei Fehlern prüfen, ob beide Dateien aus demselben abgeschlossenen Final Build stammen und passende Namen haben. Fehlende oder ungültige Gewichte, widersprüchliche Größen oder Biome und ungeeignete Höhen verhindern den Import. Das geöffnete Projekt wird erst nach erfolgreichem Import und Prüfung ersetzt.
