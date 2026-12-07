# Spiel im schmalen Fenster: Feld, Punktestand und Pause sichtbar halten

Vom PlayDrop-Team

Beim geteilten Bildschirm entscheidet die Anordnung, nicht allein die Skalierung. Halten Sie Punktestand und Pause in einer festen Zeile über dem Raster und leiten Sie die Zellgröße aus der Breite ab.

## Versuchsaufbau

Ein Raster 6×6 mit Zellen von höchstens 56 Pixeln, Punktezähler, Pause-Button und ein Punkt pro Klick. Getestet wird in einem breiten Fenster (etwa 960 Pixel) und bei 360 Pixel Breite.

## Schritte für den Test

1. Öffnen Sie beide Breiten nebeneinander und prüfen Sie, dass jede Zelle reagiert.
2. Setzen Sie Punktestand und Pause oberhalb des Rasters. Bei 360 Pixel darf nichts seitlich scrollen.
3. Klicken Sie in jeder Breite zehn Zellen, pausieren Sie und setzen Sie fort.

## Woran der Erfolg erkennbar ist

In beiden Breiten stehen zehn Punkte, in der Pause bringen Klicks nichts, danach geht es weiter. Verschwindet die Pause, rücken Sie sie nach oben. Gehen Klicks daneben, vergleichen Sie angezeigte und berechnete Zellgröße.

## Eine Änderung ausprobieren

Probieren Sie ein 8×8-Raster bei 360 Pixel. Mit 8 Pixel Rand je Seite und 2 Pixel Abstand wäre die Zelle rechnerisch nur rund 41 Pixel breit. Legen Sie vorab eine Mindestgröße fest, etwa 44 Pixel, und lassen Sie bei Unterschreitung das Raster scrollen, nie die Steuerung.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/design-a-game-for-split-screen-browser-windows) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/design-a-game-for-split-screen-browser-windows.html#lang=de)

[064-design-a-game-for-split-screen-browser-windows.png](064-design-a-game-for-split-screen-browser-windows.png)
