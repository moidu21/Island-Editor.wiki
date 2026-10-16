# Speichern und Exportieren

[Français](FR-Export) · [English](EN-Export) · [Deutsch](DE-Export)

[← Inhalt](DE-Home)

## Welcher Export ist richtig?

| Export | Zweck |
| --- | --- |
| **ZIP exportieren** | Einen Arbeitsstand sichern, den der Editor wieder öffnen kann. |
| **Kompilierte Insel exportieren** | Ein Archiv mit Dateien im Spielformat erstellen. |

Ein Arbeits-ZIP und ein kompiliertes ZIP sind bei der Modinstallation nicht austauschbar. ZIP bezeichnet die Verpackung, nicht den Verwendungszweck.

## Vor dem Export

1. Bestätigen Sie Geländeänderungen und Platzierungen in GPU 3D.
2. Wenden Sie die Bemalung im Materialfenster an.
3. Bei natürlichem Aussehen wenden Sie zuerst diese Einstellung und danach das Materialfenster an.
4. Prüfen Sie gespeicherte Küsten und Inselressourcen.
5. Wählen Sie einen neuen Dateinamen, um einen früheren Stand zu behalten.

Ohne gespeicherte Küste fragt der Editor, ob fortgefahren werden soll. Wählen Sie **Nein**, um eine Küste hinzuzufügen, oder **Ja**, wenn die Insel absichtlich keine hat. Gespeicherte Küsten garantieren nicht, dass an jeder Stelle ein Kontor gebaut werden kann.

## Kompilierter Export

Klicken Sie auf **Kompilierte Insel exportieren** und starten Sie den Export im geöffneten Fenster. Wählen Sie das Ziel-ZIP. Das Programm bereitet die Daten vor, schreibt benötigte Ressourcen und wandelt sie anschließend ins Spielformat um.

Verfolgen Sie die Schritte im Protokoll. Große Inseln können viel Zeit und Arbeitsspeicher benötigen, auch vor der abschließenden Umwandlung. Warten Sie auf die Abschlussmeldung. **Abbrechen** fordert das Beenden des laufenden Vorgangs an.

## Archiv in einem Mod verwenden

Entpacken Sie das kompilierte Archiv. Bewahren Sie die von Ihrem Mod erwarteten Ordnerpfade. Liegt ein **data**-Ordner bei, kopieren Sie auch dessen Inhalt in den **data**-Ordner des Mods und behalten Sie die vollständige Struktur bei.

Beim natürlichen Aussehen enthält dieser Ordner unter anderem eigene Materialressourcen. Nur die Inseldateien zu kopieren kann zu einem falschen Ergebnis führen. Verwenden Sie zusammengehörige Dateien aus demselben Export.

Der Export bereitet die Insel vor. Ihre Einbindung in Karte oder Spielsitzung hängt vom Mod ab. Ein ZIP im Spielordner installiert nicht automatisch eine neue Insel.

## Ergebnis prüfen

Öffnen Sie das Arbeits-ZIP erneut, um die Sicherung zu prüfen. Testen Sie danach die kompilierte Version im Spiel: Gelände aus der Nähe und Ferne, Bemalung, bebaubare Küsten, Ressourcen, Flüsse und Oberflächendetails.

Bei Abweichungen hilft die [Fehlersuche](DE-Help). Behalten Sie einen früheren funktionierenden Export zum Vergleich.
