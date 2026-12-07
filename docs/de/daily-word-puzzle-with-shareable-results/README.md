# Tägliches Worträtsel: Mitternachtswechsel und spoilerfreies Teilen

Vom PlayDrop-Team

Zwei Dinge lassen sich prüfen: Wann wechselt das Rätsel, und verrät der Teilen-Text etwas? Beides geht mit einer einstellbaren Testuhr in wenigen Minuten.

## Versuchsaufbau

Eine eigene Wortliste mit Fünf-Buchstaben-Wörtern, sechs Versuche, Eingabezeile, Farbrückmeldung und Teilen-Button. Wechsel um 00:00 in einer festen, im Spiel genannten Zeitzone. Das Wort folgt aus dem Datum, nicht aus Zufall.

## Schritte für den Test

1. Wählen Sie das Wort aus Datum und Wechselzeitpunkt. Mehrfaches Laden am selben Tag muss dasselbe Wort liefern.
2. Stellen Sie die Testuhr auf 23:59 und dann auf 00:01 in der festgelegten Zeitzone.
3. Erzeugen Sie den Teilen-Text nur aus Rätselnummer, Versuchszahl und farbigen Kästchen.
4. Fügen Sie ihn in ein leeres Textfeld ein und suchen Sie nach Lösungs- oder Ratebuchstaben.

## Woran der Erfolg erkennbar ist

Die Rätselnummer ändert sich genau einmal. Der Teilen-Text enthält keine Buchstaben des Wortes. Springt der Wechsel zur falschen Stunde, prüfen Sie die Zeitzone der Datumsberechnung. Bleibt eine Seite über Mitternacht offen, berechnen Sie die Nummer beim Teilen neu.

## Eine Änderung ausprobieren

Simulieren Sie eine andere Zeitzone im Browser. Entscheiden Sie, ob alle zum selben Zeitpunkt wechseln (feste Zone) oder lokal um Mitternacht, und prüfen Sie diese Wahl entsprechend.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/daily-word-puzzle-with-shareable-results) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/daily-word-puzzle-with-shareable-results.html#lang=de)

[063-daily-word-puzzle-with-shareable-results.png](063-daily-word-puzzle-with-shareable-results.png)
