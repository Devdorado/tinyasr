[![TinyASR Offline · DEVDORADO.IO](media/tinyasr.svg)](https://devdorado.io/)

# TinyASR Offline auf dem iPhone

[English overview](README.md) · [Beispielchat mit Audio herunterladen](https://raw.githubusercontent.com/Devdorado/tinyasr/main/examples/WhatsApp-Team.zip)

TinyASR verwandelt Sprachnachrichten, Diktate und gescannte Dokumente in durchsuchbare Texte. Die App ist in der internen TestFlight-Phase. Sie benötigt iOS 17 oder neuer. Die Bedienoberfläche ist deutsch. Deutsch, Französisch, Englisch und Spanisch sind als Sprachen für die Transkription eingebaut.

## Sprachnachrichten ohne Zwischenspeichern übernehmen

1. TinyASR nach der Installation einmal öffnen. In WhatsApp oder WhatsApp Business eine geladene Nachricht gedrückt halten und **Weiterleiten** wählen.
2. Nachricht markieren. Das Quadrat mit dem Pfeil nach oben öffnet das iOS-Teilen-Menü. In der App-Zeile **TinyASR** antippen. Unter **Mehr → Bearbeiten** kannst du die App zu den Favoriten hinzufügen.
3. Auf **In TinyASR gespeichert** warten. Auf **Fertig** tippen und anschliessend TinyASR öffnen.
4. Unter **Projekte → Eingang** die Aufnahme öffnen. Sprache wählen und **Transkribieren** antippen. Bei ZIP-Dateien oder gemischten Anhängen das Ziel unter **Neu geteilt** wählen.

<p align="center">
  <img src="media/share.png" width="32%" alt="TinyASR in der App-Zeile des iOS-Teilen-Menüs">
  <img src="media/received.png" width="32%" alt="Bestätigung nach der Übergabe an TinyASR">
</p>

Die Bilder zeigen den iOS-Simulator mit einer eigenständigen Test-App. Welche Inhalte eine App zum Teilen anbietet, hängt von der jeweiligen Quell-App ab. Ist TinyASR bei einer bestimmten Nachricht nicht sichtbar, prüfe, ob die App wirklich eine Audiodatei bereitstellt. Eine kopierte Aufnahme lässt sich auch über die Zwischenablage in **Diktat** oder **Projekte** einsetzen. Ein kopierter Link enthält keinen Ton.

## Ein Beispiel im Flugmodus

Lade den [Beispielchat](https://raw.githubusercontent.com/Devdorado/tinyasr/main/examples/WhatsApp-Team.zip) auf das iPhone. Wähle **Auf meinem iPhone** als Speicherort und lasse die ZIP-Datei geschlossen. Du kannst jetzt den Flugmodus einschalten und WLAN ausschalten.

1. Unter **Projekte → Projekt erstellen** ein Projekt namens „Reise“ anlegen. Über das Plus **Dateien oder ZIP** wählen und den Beispielchat importieren.
2. Im Thread zwei Sprachnachrichten herausfiltern. Als Sprache **Deutsch** wählen und die Transkription starten. TinyASR bis zum Abschluss offen lassen.
3. Die längere Aufnahme öffnen. Im Bereich **Sprecher und Zeiten** springen die Zeitmarken direkt zur passenden Stelle im Audio. Die künstlichen Stimmen wechseln nach ungefähr 8 und 15 Sekunden. Die Zuordnung lässt sich antippen und ändern. Sie gilt nur innerhalb dieser Aufnahme.
4. Den Filter entfernen. **Zusammenfassung, Aufgaben und Termine** öffnen. Prüfe in den Quellen, für wann die Fahrt reserviert werden soll und wann das Treffen stattfindet. Hinweise erzeugen keine Kalendereinträge.
5. **Protokoll anonymisieren …** öffnen, den Begriff `Komet42` ergänzen und die Vorschau neu erstellen. Namen, Adresse und E-Mail kontrollieren, verbliebene Angaben korrigieren oder Zeilen entfernen. Danach die Kopie bestätigen und als PDF, TXT, CSV oder JSON sichern. Suche im Ergebnis nach dem Begriff und vergleiche es mit dem [Original](examples/chat.txt).

Der Chat und die Stimmen sind erfunden. Es werden weder ein Messenger-Konto noch ein Server für diesen Test benötigt.

## Aufnehmen, scannen und wiederfinden

| Aufgabe | Bedienung |
| --- | --- |
| Diktat mit Ton aufbewahren | Nach der Aufnahme **In Projekt sichern** und **Audio und Zeitmarken mitsichern** aktivieren. Standardmässig wird nur der Text gespeichert. Die Grenze liegt bei zehn Minuten pro Transkription. |
| Durchsuchbares PDF | **Scanner → Kamera öffnen** oder **Fotos auswählen**. Seitenreihenfolge und Ausrichtung kontrollieren. **Scan als PDF sichern** enthält die fotografierten Seiten. Für einen korrigierten Text das Text-PDF wählen. |
| Weitere Chats | WhatsApp mit Medien exportieren. Bei Telegram den gesamten Desktop-Export einschliesslich JSON und Medienordner importieren. Aus Signal lassen sich einzelne Dateien und lesbare Textauszüge verwenden. Verschlüsselte Backups werden nicht geöffnet. |
| Dateien ordnen | Im Projekt Ordner und Threads anlegen. Nach Absender, Datum, Grösse und Dauer filtern. Vor dem Löschen von Dubletten prüfen, zu welchen Nachrichten sie gehören. |

## Was auf dem Gerät bleibt

Die Spracherkennung und die Bildauswertung laufen lokal. Installationen, Updates und Downloads benötigen Internet. Für die Offline-Arbeit müssen auch alle Originaldateien auf dem Gerät liegen. Wer selbst eine Cloud als Ziel wählt, kann eine synchronisierte Kopie anlegen.

**Info → App sperren** schützt die App mit Face ID, Touch ID oder Gerätecode. Die Projektablage und der Eingang sind vom Gerätebackup ausgenommen. Sichere wichtige Projekte vor dem Löschen der App.

Im Projekt über das Archivsymbol **Als Archiv sichern** wählen. Über **Projekte → Archiv wiederherstellen** wird eine unabhängige Kopie erstellt. **Projektarchive sind unverschlüsselt** und enthalten die Originaldateien, auch wenn vorher ein bereinigtes Protokoll erstellt wurde. Eine normale Zusammenfassung kann ebenfalls Namen enthalten.

Entwicklung durch [Devdorado.io](https://devdorado.io/) · iOS-Anbieter **Workandsun Canarias** (WORKANDSUN CANARIAS, SOCIEDAD LIMITADA). Bei [Rückfragen](https://devdorado.io/#contact) genügen die App-Version und die Schritte zum Nachstellen. Bitte keine privaten Chats, Aufnahmen oder Zugangsdaten senden.
