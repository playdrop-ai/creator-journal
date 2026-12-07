# Wegelegespiel: Kreis schließen, genau einmal punkten

Vom PlayDrop-Team

Punkte sind nur sicher, wenn sich das Spiel merkt, welchen Kreis es schon gewertet hat. Drehen und Weiterlegen dürfen denselben Kreis nicht erneut bezahlen.

## Versuchsaufbau

Raster 3×3: Die acht Randfelder bilden einen Ring, die Mitte bleibt leer. Zwei Stationen als feste Eckkacheln, dazu gebogene und gerade Wegkacheln mit je vier Kanten (N, O, S, W); Drehen verschiebt die Kanten um eine Position. Ein Kreis, der beide Stationen verbindet, gibt 10 Punkte.

## Schritte für den Test

1. Lassen Sie einen Klick die gehaltene Kachel um 90 Grad drehen. Vier Klicks müssen zur Ausgangslage zurückführen.
2. Erlauben Sie eine Platzierung nur, wenn Nachbarkanten Weg–Weg oder leer–leer sind. Sonst springt die Kachel mit einer Meldung zurück.
3. Schließen Sie den Ring mit der letzten Kachel.
4. Legen Sie danach eine weitere gültige Kachel.

## Woran der Erfolg erkennbar ist

Der Punktestand steigt beim Schließen auf 10 und bleibt dort. Steigt er erneut, speichern Sie pro Kreis ein Gewertet-Flag, etwa als Menge der Kachelkoordinaten. Werden gedrehte Kacheln falsch beurteilt, müssen die Kantendaten mitgedreht werden.

## Eine Änderung ausprobieren

Erweitern Sie auf 4×4, sodass zwei Kreise ein Feld teilen. Der zweite Kreis hat eine neue Koordinatenmenge und soll genau einmal zählen.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/build-a-tile-laying-path-game) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/build-a-tile-laying-path-game.html#lang=de)

[059-build-a-tile-laying-path-game.png](059-build-a-tile-laying-path-game.png)
