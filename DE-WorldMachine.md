# Eine World-Machine-Insel importieren

Anno1800IslandTool **46.227**

Die Vorlage `Template_Iles_Anno_1800.tmd` liegt im Quellcode und neben dem kompilierten Programm. **World-Machine-Vorlage öffnen** öffnet sie in der mit TMD-Dateien verknüpften Anwendung. Wählen Sie Biom und Größe, führen Sie einen **Final Build** aus und exportieren Sie alle Dateien dieses Ergebnisses. Das Gelände enthält sekundäre Grate, Schluchten und Relief auf abgerundeten Gipfeln.

## Dateien importieren

Bewahren Sie `<name>.glb`, `<name>_weights.png` und `<name>_relief.png` desselben Exports im selben Ordner auf. Klicken Sie auf **World-Machine-Insel importieren** und wählen Sie die GLB aus. Eine Ausgangsinsel ist nicht erforderlich: Eine leere Grundlage ist enthalten. Das Relief muss ein lineares monochromes 16-Bit-Bild sein. Beim Import der rohen GLB werden die Dateien erneut gelesen und das vorbereitete Paket neu erzeugt. Beim Öffnen eines Projekt-ZIPs werden dessen gespeicherte Quellen und Änderungen verwendet.

Die Metadaten bestimmen Größe, Biom und Meeresspiegel. Übliche Größen sind 192, 320, 384 und 768. Erkannte Meeresspiegel liegen zwischen 17 und 120 m; ohne diese Angabe gilt 20 m. Absolute Höhen folgen `q × 460.8 / 65535 − SeaLevel`: Der Meeresspiegel wird einmal angewendet, ohne Normalisierung oder vertikale Skalierung. Die absolute World-Machine-Obergrenze beträgt 140 m. Die Reliefauflösung muss zum Export passen; sie ist nicht auf 1025 beschränkt. Widersprüchliche Metadaten, Reliefdaten oder Höhen stoppen den Import mit einer Erklärung. Ein Export ohne Reliefdatei verwendet das Netz.

## Boden, Änderungen und Export

**Boden beim Import automatisch erzeugen** verteilt Materialien nach Biom und Relief. Der Seed reproduziert eine Variante aus großen, mittleren und kleinen Flecken. Küsten und Unterwasserbereiche bleiben geschützt. Deaktivieren Sie die Option, um die World-Machine-Gewichte zu behalten.

Normalen und Detailstufen werden aus den Geländedaten erzeugt. Die an ihre Auflösung angepasste Filterung kann feine Details in der Entfernung abschwächen. Die Regenerierung erhält Netzänderungen relativ zum Referenzrelief, einschließlich Flüssen und Küstenbereichen; das rohe Relief wird beim Export nicht erneut importiert. Ein erneuter Inselimport ersetzt das Gelände: Verwenden Sie das Projekt-ZIP, um die Bearbeitung fortzusetzen.

Unter den beiden World-Machine-Schaltflächen öffnet **World Machine von der offiziellen Website herunterladen?** die [offizielle Downloadseite](https://www.world-machine.com/download.php) in Ihrem Browser.
