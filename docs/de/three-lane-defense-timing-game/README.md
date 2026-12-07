# Ein Leuchtturm, drei Nebelspuren: Ansturm oder zeitversetzt?

Vom PlayDrop-Team

Für einen fairen Vergleich bleibt die Zahl der Nebelflecken gleich, nur Zeitpunkt und Spur ändern sich. So zeigt der Lebensbalken, was die Verteilung allein bewirkt.

## Versuchsaufbau

Drei Spuren, Nebel mit 60 Pixeln pro Sekunde, je Spur ein Strahl-Button, der seine Spur 2 Sekunden freiräumt, 2 Sekunden Abklingzeit pro Strahl und ein Lebensbalken des Leuchtturms.

## Schritte für den Test

1. Prüfen Sie, dass ein Strahl nur seine eigene Spur beeinflusst. Reagieren alle, kontrollieren Sie die Spur-IDs.
2. Lauf A: zehn Nebelflecken gleichzeitig auf Spur 1. Lauf B: dieselben zehn im Abstand von einer Sekunde reihum auf drei Spuren.
3. Drücken Sie die Strahlen in beiden Läufen nach demselben Skript.
4. Zeigen Sie nach jeder Welle den Lebensverlust je Spur. Nebel zählt, wenn er den Turm erreicht.

## Woran der Erfolg erkennbar ist

In Lauf A trägt eine Spur den ganzen Schaden, in Lauf B verteilt er sich, und die Endwerte der Lebensbalken unterscheiden sich. Sind sie gleich, fehlt die Abklingzeit, oder der Strahl wirkt auf alle Spuren.

## Eine Änderung ausprobieren

Verlängern Sie den Strahl bei sonst gleichem Skript auf 3 Sekunden und prüfen Sie, ob der Ansturm noch bedrohlich bleibt. Das zeigt, ab wann ein neues Signal nötig wird.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/three-lane-defense-timing-game) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/three-lane-defense-timing-game.html#lang=de)

[071-three-lane-defense-timing-game.png](071-three-lane-defense-timing-game.png)
