# Virtuelles Tier mit Tagesrhythmus: Hunger und Energie nach Pausen

Vom PlayDrop-Team

Der Zustand nach der Rückkehr sollte aus der verstrichenen Zeit berechnet werden. So ist eine kurze Pause kaum zu spüren, eine lange deutlich, und die Rechnung bleibt nachvollziehbar.

## Versuchsaufbau

Ein rundes Tier, Balken für Hunger und Energie (Start 100, minus 1 alle 2 Sekunden, nie unter 0), ein Napf (+30 Hunger) und ein Bett (+40 Energie), beide bei 100 gedeckelt. Die Werte sind Entwurfswerte zum Ausprobieren.

## Schritte für den Test

1. Lassen Sie beide Balken sinken und klemmen Sie sie bei 0.
2. Füttern Sie bei 95 Hunger. Der Balken muss bei 100 enden.
3. Speichern Sie einen Zeitstempel und simulieren Sie die Rückkehr nach 10 und nach 60 Sekunden.

## Woran der Erfolg erkennbar ist

Rechnerisch 95 nach 10 Sekunden, 70 nach 60 Sekunden und 0 nach 200 Sekunden. Bleibt alles unverändert, wird nur in einem Timer gezählt, der in einem verborgenen Tab gedrosselt sein kann: Berechnen Sie die Änderung aus der Zeitdifferenz.

## Eine Änderung ausprobieren

Lassen Sie 200 Sekunden verstreichen, bis beide Balken bei 0 stehen, und prüfen Sie, dass Napf und Bett unterschiedliche Beträge zurückgeben. Dann hat die Rückkehr eine Entscheidung (erst essen oder erst schlafen), statt automatisch aufzufüllen.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/make-a-virtual-pet-with-a-daily-routine) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/make-a-virtual-pet-with-a-daily-routine.html#lang=de)

[088-make-a-virtual-pet-with-a-daily-routine.png](088-make-a-virtual-pet-with-a-daily-routine.png)
