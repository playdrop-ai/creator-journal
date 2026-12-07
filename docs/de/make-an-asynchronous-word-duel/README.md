# Asynchrones Wortduell: Was passiert beim doppelten Abschicken?

Vom PlayDrop-Team

Ein Duell läuft über mehrere Sitzungen, also kann derselbe Zug nach dem Wiederöffnen zweimal ankommen. Der zweite Versuch ändert den Spielstand nicht; zusätzlich kann eine kurze, neutrale Notiz „Zug bereits gespielt“ erscheinen.

## Versuchsaufbau

Ein gesuchtes Fünf-Buchstaben-Wort, ein Hinweis, eine Antwortbox, ein Zugstatus und eine Punkteanzeige. Person 1 sendet Wort und Hinweis, Person 2 antwortet nach erneutem Öffnen.

## Schritte für den Test

1. Person 1 gibt Wort und Hinweis ein und drückt „Senden“. Der Status lautet „Wartet“, das Wort bleibt verborgen.
2. Laden Sie die Seite neu und raten Sie als Person 2. Der Zug wird gewertet, der Status lautet „Abgeschlossen“.
3. Senden Sie dieselbe Antwort zweimal: per Doppelklick und noch einmal nach erneutem Laden.

## Woran der Erfolg erkennbar ist

Der Punktestand steigt genau einmal. Verdoppelt er sich, prüfen Sie den Status vor der Wertung und setzen ihn, bevor Punkte vergeben werden. Startet der Zug beim Laden neu, laden Sie die gespeicherten Daten.

## Eine Änderung ausprobieren

Öffnen Sie denselben gespeicherten Zug in zwei Tabs und senden Sie in beiden. Der zweite Tab arbeitet mit veraltetem Status. Prüfen Sie, dass auch hier nur einmal gewertet wird.

[Passende PlayDrop-Anleitung](https://www.playdrop.ai/de/create/learn/make-an-asynchronous-word-duel) · [Spielbares Beispiel öffnen](https://www.playdrop.ai/create/exercises/make-an-asynchronous-word-duel.html#lang=de)

[092-make-an-asynchronous-word-duel.mp4](092-make-an-asynchronous-word-duel.mp4)
