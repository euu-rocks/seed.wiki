* [Einleitung](#einleitung)
* [Transformation erstellen](#transformation-erstellen)
* [Elemente](#elemente)
* [Unterobjekte](#unterobjekte)

## Einleitung ##

Transformationen dienen dazu, die Werte bestimmter Felder einer Entität in die Felder einer anderen Entität zu kopieren. Feldinhalte von Unterobjekten können ebenfalls kopiert werden. 

Transformationen können zum Erstellen von Enitäten auf Grundlage anderen Enitäten genutzt werden, z.B. um eine Rechnung aus den Daten eines Auftrags zu erzeugen. Transformationen können aber auch zum Übertragen von bestimmten Feldwerten in eine andere, bestehende Entität verwendet werden.

Transformationen können Funktionen aufrufen und durch Berechtigungen auf bestimmte Rollen eingeschränkt werden.

## Transformation erstellen ##

Unter dem Menüpunkt Administration / Entitäten / Transformationen wird über die Schaltfläche **Neue Transformation** eine neue Transformation erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transform/transformer_create.png]]

Im anschließenden Dialog muß eine **Quell-Entität** und eine **Ziel-Entität** gewählt werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transform/transformer_create_dialog.png]]

## Elemente ##

Ein Element definiert die Beziehung zwischen einem Feld in der Quell-Entitität und einem Feld in der Ziel-Entität.
Es können nur Felder des selben Datentyps verbunden werden. Wenn Felder auch in beiden Entitäten den gleichen Namen haben, können über die Schaltfläche **Automatisch verbinden** automatisch entsprechende Elemente angelegt werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transform/transformer_elements.png]]

Über die Schaltfläche **Neues Element** konnen Elemente auch manuell angelegt werden.

## Unterobjekte ##

Es können auch Werte von Unterobjekt-Feldern übertragen werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transform/transformer_nesteds.png]]

Über die Schaltfläche **Neue Transformation** im Reiter Unterobjekte kann eine neue Beziehung zwischen einem **Quell-Unterobjekt** und einen **Ziel-Unterobjekt** definiert werden. 

### Unterobjekt-Elemente ###

Die Definition von Unterobjekt-Elementen entspricht der von einfachen [Elementen](#elemente).

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transform/transformer_nested_elements.png]]


