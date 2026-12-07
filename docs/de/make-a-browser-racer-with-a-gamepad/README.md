# Controller mitten in der Kurve abgezogen: Tastatur-Fallback zuerst

Vom PlayDrop-Team

Bevor Sie Controller-Unterstützung versprechen, muss das Spiel das Abziehen überstehen. Eine gute Wahl: nahtlos auf die Tastatur umschalten, gehaltene Eingaben löschen und den Wechsel kurz anzeigen.

## Versuchsaufbau

Ein Auto in der Draufsicht, eine Oval-Strecke, ein Zeitmesser für drei Runden. Stick lenkt, eine Taste bremst, eine startet neu; gespiegelt auf Pfeiltasten, Leertaste und R. Der Controller wird mitten in einer Runde getrennt.

## Schritte für den Test

1. Belegen Sie alle drei Aktionen doppelt. Driftet das Auto bei zentriertem Stick, ergänzen Sie eine Totzone.
2. Zählen Sie eine Runde erst nach einem Mittelpunkt-Checkpoint, sonst wird beim Überfahren der Linie doppelt gezählt.
3. Lenken Sie voll ein und ziehen Sie dann den Controller ab. Fahren Sie auf der Tastatur weiter.

## Woran der Erfolg erkennbar ist

Das Auto lenkt nicht weiter in die Kurve, die Tastatur übernimmt Lenken, Bremsen und Neustart, und die Rundenzählung läuft weiter. Bleibt die Lenkung hängen, wird der letzte Stickwert beim Trennen (Ereignis gamepaddisconnected) nicht gelöscht.

## Eine Änderung ausprobieren

Stecken Sie den Controller mitten in der Runde wieder an und prüfen Sie, ob er wieder übernimmt, ohne dass ein alter Tastenzustand das Auto stört.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/make-a-browser-racer-with-a-gamepad) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/make-a-browser-racer-with-a-gamepad.html#lang=de)

[037-make-a-browser-racer-with-a-gamepad.mp4](037-make-a-browser-racer-with-a-gamepad.mp4)
