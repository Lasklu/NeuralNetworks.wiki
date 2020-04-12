## CrossEntropyLossFunction

###  Fehlerfunktion

Diese Fehlerfunktion (auch bekannt als log-loss) bestimmt den Fehler von einer Klassifikationsmodell, dessen Output ein Wahrscheinlichkeitswert zwischen 0 und 1 ist. Die Funktion wächst, wenn die Divergenz zwischen der vom Modell bestimmten Wahrscheinlichkeit und der wirklichen Wahrscheinlichkeit wächst. Das Ziel sollte es also (wie bei jeder Fehlerfunktion) sein, den Funktionswert zu minimieren

### Entropy / Entropie

Entropie quantifiziert den Informationsgehalt einer Nachricht. Er deckelt also die mögliche Kompression einer Nachricht (Wert, der bestimmt, wie weit sich eine Nachricht ohne Informationsverlust komprimieren lässt.

### Surprisal / Überraschungswert

Werden Nachrichten stärker, als ihre Entropie, komprimiert, so können die Daten nur noch teilweise fehlerfrei bestimmt werden. Der Rest muss vorhergesagt werden. Kann man eine Nachricht nun nicht perfekt vorhersagen, so wird dies durch den Überraschungswert quantifiziert. Kann eine Nachricht nur mit einer geringen Wahrscheinlichkeit vorhergesagt werden, so ist der Surprisal umso höher.
Die Surprisal entspricht also dem Wert der Entropie, wenn die Nachricht mit einer 100%igen Wahrscheinlichkeit vorhergesagt werden kann. Das ist dann die geringste Surprisal. 

### Crossentropy

Die Crossentropy von p nach q (H(p,q)) entspricht nun dem erwarteten Überraschungswert, wenn Daten mit der Wahrscheinlichkeitsverteilung q vorhergesagt werden, aber passend zu der Wahrscheinlichkeitsverteilung p erzeugt worden sind.
Die Crossentropy ist am geringsten, wenn gilt: q = p

### Kullback Leibler Divergence
Die Distanz/Divergenz zwischen zwei Verteilungen p und q ist mit der Kullback-Leibler-Divergenz messbar. Diese lässt sich aus der Differenz aus der Crossentropy und der Entropy ermitteln. 
Sie ist also die Differenz aus dem übermittelten Informationsgehalt und dem minimal möglichem Informationsgehalt.

## Generalization Error vs. Training Error

### Generalization Error
Die Fehlerrate, den wir auf unserem trainierten Modell erwarten, wenn wir es auf unbekannte Daten anwenden. Um ihn genau bestimmen zu können, müssten wir dies auf unendlich vielen unbekannten Daten anwenden. Das ist in der Realität offensichtlich nicht praxistauglich

### Training Error
Die Fehlerrate von unserem trainierten Modell, wenn wir es auf unseren Trainingsdaten anwenden.

###Generalization Gap

Das ist einfach nur der Abstand zwischen dem Training Error und Generalization Error. So kann overfit erkannt werden.

### Overfitting

Overfitting ist dann der Fall, wenn der Generalization Error deutlich höher als der Training Error ist, also die Performance des berechneten Modells auf den Trainingsdaten besser ist, als die Performance auf den Testdaten. Mit anderen Worten, werden also die Trainingsdaten auswendig gelernt.

### Komplexität eines Netzes

Die Komplexität des Netzes (bei steigender Komplexität steigt die Gefahr des Overfittings) hängt vereinfacht gesprochen zu einem großen Anteil von folgenden Faktoren ab:

* Je höher die Zahl der tuneable Parametern ist, desto höher die Komplexität / die Gefahr des Overfittings

* Die von den Parametern angenommenen Werte (wenn die Gewichte des NN einen größeren Wertebereich besitzen, steigt die Gefahr des Overfittings)

* Die Größe des Trainingsdatensatzes (Anzahl der Einträge --> je weniger Einträge, desto leichter das Auswendiglernen, also desto größer das Risiko des Overfittings)

## Methoden, um Overfitting zu verhindern

### Weight Decay
Weight Decay ist eine Methode, um die Anzahl der Parameter eines Netzes zu regulieren.

1. Komplexität der vom NN modellierten Funktion bestimmen
Dabei wird die Komplexität der vom Modell bestimmten Funktion (f(x) = w^t * x (x ist der input und w der Gewichtsvektor) gemessen und bewertet. Die Idee ist hierbei, den Gewichtsvektor zu normieren: || w^2 || . Dieser stellt dann die Komplexität der modellierten Funktion dar. Meist wird bei der Normierung einfach jeder Wert im Gewichtsvektor quadriert und dann werden alle Werte summiert.

2. Komplexität gering halten
Die Komplexität der Funktion soll nun gering gehalten wird. Dabei wird die Fehlerfunktion modifiziert:
Zu der normalen Funktion wird nun noch der normierte Gewichtsvektor || w^2 || , als sogenannter _penalty term_ addiert.
Ziel ist es jetzt nicht mehr nur den Fehler auf den Trainingsdaten zu reduzieren, sondern die Reduktion des Fehlers auf den Trainingsdaten **und** den penalty Term zu minimieren.

### Droput 

# Dropout schmeißt Neuronen raus. Alles weitere werde ich morgen lesen, sonst gibt es morgen kein Frühstück! Grüße!