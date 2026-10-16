# GPU-3D-Gelände

[Français](FR-Terrain) · [English](EN-Terrain) · [Deutsch](DE-Terrain)

[← Inhalt](DE-Home)

Öffnen Sie den **GPU-3D-Geländeeditor** im Hauptfenster. **Aktives Werkzeug** bestimmt die Funktion des Linksklicks. Der Hilfetext darunter erklärt die passenden Mausgesten.

## Ansicht bewegen

Im Navigationsmodus drehen Sie die Ansicht durch Ziehen mit der linken oder rechten Maustaste. Mit gedrücktem Mausrad verschieben Sie sie; mit dem Mausrad zoomen Sie. **Draufsicht**, **Isometrisch** und **Einpassen** stellen schnell eine übersichtliche Ansicht her.

## Gelände und Pinsel

| Werkzeug oder Einstellung | Wirkung |
| --- | --- |
| Gelände anheben | Hebt die bemalte Fläche an. |
| Gelände absenken | Senkt die bemalte Fläche ab. |
| Gelände glätten | Verringert Höhenunterschiede; mit Zielhöhe nähert sich der Boden diesem Niveau. |
| Einebnen | Setzt die Fläche auf die Zielhöhe. Ohne Zielhöhe zählt der zuerst berührte Punkt. |
| Höhe aufnehmen | Merkt sich die Höhe des angeklickten Punkts. |
| Diese Höhe verwenden | Übernimmt den eingegebenen Wert als Zielhöhe. |
| Zielhöhe löschen | Arbeitet wieder ohne gespeicherte Höhe. |
| Radius | Größe der betroffenen Fläche. |
| Stärke | Ausmaß der Änderung. Beginnen Sie mit geringer Stärke. |
| Muster | Pinselform: Kreis, Quadrat, Raute, Stern oder unregelmäßig. |
| Weicher Rand | Weicher Übergang beim Anheben, Absenken und Glätten. |

Halten Sie zum Malen die linke Maustaste gedrückt. **Rückgängig / Wiederherstellen** sowie **Strg+Z / Strg+Y** nutzen den verfügbaren Verlauf vor dem Anwenden oder Bestätigen.

## Eigenes Gelände importieren

Unter **Insel → OBJ-/glTF-Gelände importieren** wählen Sie **OBJ-/glTF-/GLB-Mesh laden**.

- **X/Z an aktive Inselfläche anpassen** passt Breite und Länge an die Insel an.
- **Quell-Meeresspiegel** bezeichnet die Wasserhöhe Ihrer Datei. Leer verwendet das Feld die vorgesehene Referenz oder null.
- Modelltexturen werden nicht übernommen. Bemalen Sie das Gelände anschließend.
- Zu große Höhen können proportional reduziert werden, damit sie zum Spielformat passen.

Exportieren Sie vor dem Ersetzen des Geländes eine Sicherung.

## Inselfläche zeichnen

Die Inselfläche beschreibt die Form der Insel innerhalb der Karte.

| Funktion | Wirkung |
| --- | --- |
| Inselbereich hinzufügen | Zeichnet eine Erweiterung mit dem Pinsel. |
| Inselbereich entfernen | Markiert einen Bereich zur Entfernung beim Anwenden. |
| Feine Erweiterung | Hebt nur die gezeichnete Form an und lässt den Rest unter Wasser. |
| Höhe des neuen Landes | Höhe der hinzugefügten Fläche. |
| Inselfläche anwenden | Übernimmt die gezeichnete Form. |
| Zeichnung verwerfen | Verwirft die noch nicht angewendete Zeichnung. |
| Maximale Erweiterung erstellen und laden | Bereitet die größte durch die Projektabmessungen erlaubte Erweiterung vor. |

## Einstellungen und Bestätigung

**Detailstufe (LOD)** wählt die angezeigte Stufe. **Zusammengeführtes Mesh neu aufbauen** lädt deren Oberfläche neu. **Maximalen Rand einpassen (grau)** zeigt die Kartengrenzen.

**Übergänge der Nahdarstellung reparieren** behebt Geländebrüche, die auf einer bearbeiteten Insel aus der Nähe sichtbar werden. Exportieren Sie danach die vollständige Insel. Dies ist kein optischer Filter.

- **Gesamtes Gelände bestätigen** übernimmt Änderungen und ausstehende Platzierungen und lässt den Editor offen.
- **Bestätigen und schließen — bereit für Export** übernimmt Änderungen und schließt die Ansicht.
- **Ohne Bestätigung schließen** verwirft ausstehende Änderungen. Bereits angewendete Vorgänge bleiben erhalten.

Wenn nur das Aussehen der Felsen geändert werden soll, verwenden Sie [Materialien](DE-Materials) und das [natürliche Aussehen](DE-Appearance), nicht die Geländepinsel.
