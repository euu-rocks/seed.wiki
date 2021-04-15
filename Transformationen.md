* [Einleitung](#einleitung)
* [Transformation erstellen](#transformation-erstellen)
* [Elemente](#elemente)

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

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transform/transformer_elements.png]]

