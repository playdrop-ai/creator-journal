# Idle-Spiel: Offline-Belohnung nach 5 Minuten oder einer ganzen Nacht

Vom PlayDrop-Team

Der Rückkehr-Bildschirm muss drei Zahlen trennen: vergangene Zeit, angerechnete Zeit und Münzen. Dann sieht niemand die Kappung als Verlust.

## Versuchsaufbau

Ein Münzzähler, 2 Münzen pro Sekunde, Offline-Grenze 60 Minuten, ein Feld „Minuten abwesend“ zum Testen ohne Warten und ein Rückkehr-Bildschirm.

## Schritte für den Test

1. Berechnen Sie die angerechnete Zeit als Minimum aus Abwesenheit und 60 Minuten und multiplizieren Sie erst danach mit der Rate.
2. Zeigen Sie drei Zeilen: Abwesend, Angerechnet, Münzen.
3. Testen Sie 5, 30, 60 und 90 Minuten sowie eine ganze Nacht mit 480 Minuten.

## Woran der Erfolg erkennbar ist

Soll-Werte: 5 Minuten ergeben 600, 30 ergeben 3.600, 60 ergeben 7.200, 90 ergeben 7.200 und 480 ergeben 7.200 Münzen. Zahlt 90 Minuten 10.800, wird die Grenze nach der Multiplikation angewendet.

## Eine Änderung ausprobieren

Heben Sie die Grenze auf 120 Minuten an: 90 Minuten sollten nun 10.800 zahlen. Prüfen Sie außerdem eine zurückgestellte Systemuhr, die negative Abwesenheit liefert, und begrenzen Sie sie auf 0.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/create-an-idle-game-with-offline-earnings) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/create-an-idle-game-with-offline-earnings.html#lang=de)

[042-create-an-idle-game-with-offline-earnings.png](042-create-an-idle-game-with-offline-earnings.png)
