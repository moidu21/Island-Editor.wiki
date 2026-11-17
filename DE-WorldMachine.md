# Eine World-Machine-Insel importieren

Anno1800IslandTool **46.221**

Die mit Quellcode und Programm gelieferte Vorlage `Template_Iles_Anno_1800.tmd` bereitet die Dateien für den Editor vor. Öffnen Sie sie über die Editor-Schaltfläche, wählen Sie Biom und Größe und führen Sie einen **Final Build** aus. Exportieren Sie alle Dateien aus demselben Ergebnis.

## Dateien und Relief

GLB, Gewichtstexturen und `relief.png` müssen zusammen im selben Ordner bleiben. Wählen Sie die GLB über **World-Machine-Insel importieren**. Eine vorhandene 16-Bit-Graustufen-PNG für das Relief wird automatisch erkannt und erhält mehr Details als das Netz allein. Ältere Exporte ohne Relief werden weiterhin unterstützt.

Die Metadaten legen Größe, Biom und Meeresspiegel fest. Übliche Größen sind 192, 320, 384 und 768. Erkannte Meeresspiegel liegen zwischen 17 und 120 m; ältere Exporte ohne diese Angabe verwenden 20 m. Die Reliefumrechnung lautet `q × 460.8 / 65535 − SeaLevel`. Die absolute World-Machine-Obergrenze beträgt 140 m: Das Bild darf nicht auf seinen gesamten Wertebereich normalisiert werden. Die Reliefauflösung muss zum Export passen; sie ist nicht auf 1025 beschränkt.

Erkannte, aber beschädigte Metadaten, widersprüchliche Kopien, ein nicht zur GLB passendes Relief oder unzulässige Höhen stoppen den Import mit einer Erklärung. Die Höhen werden nicht automatisch skaliert, um solche Fehler zu verdecken.

## Boden und Speichern

**Boden beim Import automatisch erzeugen** verteilt Materialien nach Biom und Relief. Ein Seed reproduziert eine Variante. Deaktivieren Sie die Option, um die World-Machine-Gewichte beizubehalten. Große, mittlere und kleine Flecken erzeugen Unterschiede; Küsten- und Unterwasserbereiche bleiben geschützt.

Das detaillierte Relief dient zum Neuaufbau von Detailstufen und Normalen. Änderungen bleiben relativ zur Referenzoberfläche erhalten. Speichern Sie ein Projekt-ZIP, um bearbeitbare Daten zu behalten. Für ein beim früheren Import fehlendes Relief importieren Sie die Insel erneut mit der zugehörigen Datei.

Weiter: [Für das Spiel exportieren](DE-Export) · [Region erstellen](DE-Regions)


## World-Machine-Template und Relief — 46.221

Das mitgelieferte Template enthält nun sekundäre Grate, breitere Schluchten und Relief auf abgerundeten Gipfeln. Importieren Sie die **rohe GLB-Datei** zusammen mit `<Name>_weights.png` und `<Name>_relief.png` aus **demselben Export** im selben Ordner. Das Relief verwendet lineare 16-Bit-Graustufen. Beim Import werden die Dateien neu gelesen und das vorbereitete Paket neu erstellt; beim Öffnen eines älteren Projekts bleiben dessen gespeicherte Quellen und Änderungen bewusst erhalten.

Die Höhen sind absolut: `q × 460,8 / 65535 − seaLevel`, ohne Normalisierung oder vertikale Skalierung. Entfernte Netze und Höhenseiten werden entsprechend ihrer Auflösung gefiltert, wodurch feine Details in der Entfernung abgeschwächt werden können. Die Filterung bleibt in dieser Version unverändert. Die Regenerierung erhält Netzänderungen relativ zum Referenzrelief, statt das rohe Relief beim Export erneut zu importieren. Ein erneuter Inselimport beginnt einen neuen Import und sollte nicht zur Aktualisierung eines bereits bearbeiteten Projekts verwendet werden.
