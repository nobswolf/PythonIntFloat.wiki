IntFloat sind ein Datentyp, der es erlaubt exakt zu rechnen. Er stellt quasi ein Bindeglied zu Algebra-Systemen dar.

In den meisten Programmiersprachen und Datenbanken haben wir Datentypen wie Ganzzahlen mit denen man exakt zählen kann. Dann gibt es Rationale Zahlen, mit denen sich auch Brüche gut darstellen lassen. Und es gibt Dezimalzahlen, die eine bestimmte feste Anzahl von Nachkommastellen erlauben. Und es gibt natürlich die Fließkommazahlen, die aber nun wieder den "Makel" haben eben nicht exakt zu rechnen.

Dieser Datentyp hier erlaubt es nun, solche Zahlen wie "eine Dreiviertel Million" genau so zu speichern wie man sich das intuitiv vorstellt. Und in einem zweiten Objekt des gleichen Datentyps steht der Wert "Zwei Drittel Milliardstel".
Damit das so einfach funktioniert muss man sich davon verabschieden, dass die Zehnerpotenz der Zahl gleich die Größenordnung angibt. Eine normalisierte Zahl in diesem Datentyp hat keine Mantisse in einer Dekade, so wie man das in der wissenschaftlichen Schreibweise erwartet. Sie kann in jeder beliebigen größeren Dekade liegen.
Der Nutzen dieses Datentyps liegt in seiner Exaktheit. 

Aktuell ist dieser Sourcecode noch sehr jung. Die Roadmap sieht etwa so aus:

1. Behebung von Fehlern
2. Verbesserung der Nützlichkeit wie Interaktion mit anderen Datentypen
3. Optimierung


