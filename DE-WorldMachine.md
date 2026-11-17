# Eine World-Machine-Insel importieren

Anno1800IslandTool **46.218**

Die mit Quellcode und Programm gelieferte Vorlage `Template_Iles_Anno_1800.tmd` bereitet die Dateien für den Editor vor. Öffnen Sie sie über die Editor-Schaltfläche, wählen Sie Biom und Größe und führen Sie einen **Final Build** aus. Exportieren Sie alle Dateien aus demselben Ergebnis.

## Dateien und Relief

GLB, Gewichtstexturen und `relief.png` müssen zusammen im selben Ordner bleiben. Wählen Sie die GLB über **World-Machine-Insel importieren**. Eine vorhandene 16-Bit-Graustufen-PNG für das Relief wird automatisch erkannt und erhält mehr Details als das Netz allein. Ältere Exporte ohne Relief werden weiterhin unterstützt.

Die Metadaten legen Größe, Biom und Meeresspiegel fest. Übliche Größen sind 192, 320, 384 und 768. Erkannte Meeresspiegel liegen zwischen 17 und 120 m; ältere Exporte ohne diese Angabe verwenden 20 m. Die Reliefumrechnung lautet `q × 460.8 / 65535 − SeaLevel`. Die absolute World-Machine-Obergrenze beträgt 140 m: Das Bild darf nicht auf seinen gesamten Wertebereich normalisiert werden. Die Reliefauflösung muss zum Export passen; sie ist nicht auf 1025 beschränkt.

Erkannte, aber beschädigte Metadaten, widersprüchliche Kopien, ein nicht zur GLB passendes Relief oder unzulässige Höhen stoppen den Import mit einer Erklärung. Die Höhen werden nicht automatisch skaliert, um solche Fehler zu verdecken.

## Boden und Speichern

**Boden beim Import automatisch erzeugen** verteilt Materialien nach Biom und Relief. Ein Seed reproduziert eine Variante. Deaktivieren Sie die Option, um die World-Machine-Gewichte beizubehalten. Große, mittlere und kleine Flecken erzeugen Unterschiede; Küsten- und Unterwasserbereiche bleiben geschützt.

Das detaillierte Relief dient zum Neuaufbau von Detailstufen und Normalen. Änderungen bleiben relativ zur Referenzoberfläche erhalten. Speichern Sie ein Projekt-ZIP, um bearbeitbare Daten zu behalten. Für ein beim früheren Import fehlendes Relief importieren Sie die Insel erneut mit der zugehörigen Datei.

Weiter: [Für das Spiel exportieren](DE-Export) · [Region erstellen](DE-Regions)
