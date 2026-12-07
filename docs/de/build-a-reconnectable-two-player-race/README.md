# Verbindung am Kontrollpunkt weg: gleiche Runde, gleiche Position?

Vom PlayDrop-Team

Ein Banner „Verbindung wird wiederhergestellt“ beweist nicht, dass das Rennen richtig weitergeht. Entscheidend ist, dass beide Bildschirme danach dieselbe Runde, denselben Kontrollpunkt und dieselbe Position zeigen.

## Versuchsaufbau

Zwei Läufer, eine Rundstrecke mit drei Kontrollpunkten und drei Runden, ein Rundenzähler und ein Banner. Die Verbindung lässt sich in einem von zwei Browserfenstern über den Offline-Modus der Entwicklerwerkzeuge trennen.

## Schritte für den Test

1. Lassen Sie Runde und Position nur an Kontrollpunkten wechseln. Mehrfache Treffer desselben Punktes werden ignoriert.
2. Trennen Sie ein Fenster am zweiten Kontrollpunkt der zweiten Runde. Das andere zeigt ein Banner und nach zehn Sekunden ein Timeout.
3. Verbinden Sie vor dem Timeout wieder und vergleichen Sie beide Bildschirme.

## Woran der Erfolg erkennbar ist

Beide zeigen Runde 2, Kontrollpunkt 2 und dieselbe Läuferposition. Springt ein Läufer zum Start zurück, stellen Sie vom zuletzt gespeicherten Kontrollpunkt wieder her. Endet das Warten nie, fehlt das Timeout.

## Eine Änderung ausprobieren

Trennen Sie zwischen zwei Kontrollpunkten. Der Läufer setzt nun am letzten Kontrollpunkt fort, und die Strecke dazwischen geht verloren. Prüfen Sie, ob das für Ihr Spiel akzeptabel ist.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/build-a-reconnectable-two-player-race) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/build-a-reconnectable-two-player-race.html#lang=de)

[070-build-a-reconnectable-two-player-race.png](070-build-a-reconnectable-two-player-race.png)
