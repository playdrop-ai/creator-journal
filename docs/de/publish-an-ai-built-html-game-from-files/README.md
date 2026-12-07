# Lokal läuft's, aber lädt das Bild auch online?

Vom PlayDrop-Team

Ein Spiel kann lokal funktionieren und veröffentlicht Bilder verlieren, etwa durch einen falsch geschriebenen Dateinamen. Manche Systeme ignorieren Groß- und Kleinschreibung, manche Webserver nicht. Ein absichtlich fehlendes Bild zeigt, wie sich der Fehler äußert.

## Versuchsaufbau

Ein Münzfänger mit Korb, Münze und Hintergrund, bewegt mit Pfeil links und rechts. Die Seite und drei Bilder (basket, coin, background) liegen in einem Ordner, nur relative Pfade wie coin.png.

## Schritte für den Test

1. Öffnen Sie die Vorschau. Alle drei Bilder müssen zu sehen sein.
2. Benennen Sie die Münzdatei um und laden Sie neu. Lesen Sie in den Entwicklerwerkzeugen (Netzwerk) den nicht gefundenen Dateinamen ab und benennen Sie sie zurück.
3. Veröffentlichen Sie das Spiel und öffnen Sie es in einem privaten Fenster.

## Woran der Erfolg erkennbar ist

Beim Umbenennen fehlt nur die Münze, und Sie können die fehlende Datei benennen. Im privaten Fenster erscheinen alle drei Bilder, weil keine zwischengespeicherte Kopie einspringt. Bleibt Grafik leer, vergleichen Sie Schreibweise und Großbuchstaben von Datei und Pfad exakt und prüfen, ob ein absoluter Pfad auf Ihren Rechner zeigt.

## Eine Änderung ausprobieren

Ergänzen Sie einen Platzhalter für fehlende Bilder, etwa einen farbigen Kreis statt der Münze, und schreiben Sie den Dateinamen in die Konsole. So bleibt das Spiel spielbar, und der Fehler bleibt auffindbar.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/publish-an-ai-built-html-game-from-files) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/publish-an-ai-built-html-game-from-files.html#lang=de)

[039-publish-an-ai-built-html-game-from-files.mp4](039-publish-an-ai-built-html-game-from-files.mp4)
