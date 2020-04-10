##  Fehlerfunktion

Diese Fehlerfunktion (auch bekannt als log-loss) bestimmt den Fehler von einer Klassifikationsmodell, dessen Output ein Wahrscheinlichkeitswert zwischen 0 und 1 ist. Die Funktion wächst, wenn die Divergenz zwischen der vom Modell bestimmten Wahrscheinlichkeit und der wirklichen Wahrscheinlichkeit wächst. Das Ziel sollte es also (wie bei jeder Fehlerfunktion) sein, den Funktionswert zu minimieren

## Entropy / Entropie

Entropie quantifiziert den Informationsgehalt einer Nachricht. Er deckelt also die mögliche Kompression einer Nachricht (Wert, der bestimmt, wie weit sich eine Nachricht ohne Informationsverlust komprimieren lässt.

## Surprisal / Überraschungswert

Werden Nachrichten über ihre Entropie komprimiert, so können die Daten nur noch teilweise fehlerfrei bestimmt werden. Der Rest muss vorhergesagt werden. Kann man eine Nachricht nun nicht perfekt vorhersagen, so wird dies durch den Überraschungswert quantifiziert. Kann eine Nachricht nur mit einer geringen Wahrscheinlichkeit vorhergesagt werden, so ist der Surprisal umso höher.

## Crossentropy

Die Crossentropy 