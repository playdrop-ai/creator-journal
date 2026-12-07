# Rhythmusspiel: Eingabeversatz mit acht Taps schätzen

Vom PlayDrop-Team

Der Median ist robuster als der Durchschnitt, weil ein einzelner Ausreißer ihn kaum verschiebt. Vergleichen Sie dieselbe Notenfolge mit und ohne Versatz.

## Versuchsaufbau

Ein Klick mit 100 BPM (0,6 Sekunden Abstand), ein pulsierender Kreis, ein Tap-Button. Bewertung: Perfect bis 50 ms, Good bis 120 ms, sonst Miss. Taps mehr als 300 ms neben einem Schlag werden ignoriert.

## Schritte für den Test

1. Spielen Sie acht Klicks und zeigen Sie je Tap die Abweichung in Millisekunden.
2. Nehmen Sie den Median der acht Werte als Versatz und ziehen Sie ihn von späteren Taps ab.
3. Spielen Sie dieselbe Acht-Noten-Folge mit Versatz aus und an und zeigen Sie beide Trefferzählungen.

## Woran der Erfolg erkennbar ist

Beispielwerte 70, 75, 78, 80, 82, 85, 90 und 250 ms ergeben den Median 81 ms; der Durchschnitt läge bei etwa 101 ms und würde fast alle echten Taps überkorrigieren. Wer rund 80 ms zu spät tippt, landet mit Versatz nahe null. Sind beide Zählungen gleich, wird der Versatz erst nach der Bewertung abgezogen.

## Eine Änderung ausprobieren

Lassen Sie alle acht Taps außerhalb von 300 ms liegen. Das Spiel soll eine Meldung zeigen, statt aus einer leeren Liste einen Versatz zu berechnen.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/build-a-rhythm-game-with-a-calibration-screen) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/build-a-rhythm-game-with-a-calibration-screen.html#lang=de)

[017-build-a-rhythm-game-with-a-calibration-screen.png](017-build-a-rhythm-game-with-a-calibration-screen.png)
