* [Einleitung](#einleitung)
* [Transformation erstellen](#transformation-erstellen)
* [Elemente](#elemente)
* [Unterobjekte](#unterobjekte)
* [Funktionen](#funktionen)
* [Berechtigungen](#berechtigungen)

## Einleitung ##

Transformationen dienen dazu, die Werte bestimmter Felder einer [[Entitäten|Entitäten]] in die Felder einer anderen Entität zu kopieren. Feldinhalte von Unterobjekten können ebenfalls kopiert werden. 

Transformationen können zum Erstellen von Enitäten auf Basis anderer Enitäten genutzt werden, z.B. um eine Rechnung aus den Daten eines Auftrags zu erzeugen. Transformationen können aber auch zum Übertragen von bestimmten Feldwerten in eine andere, bestehende Entität verwendet werden.

Transformationen können benutzerdefinierte [Funktionen](#funktionen) auslösen und durch [Berechtigungen](#berechtigungen) auf bestimmte Rollen eingeschränkt werden.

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

## Funktionen ##

Beim Ausführen einer Transformation können benutzerdefinierte Funktionen ausgelöst werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transform/transformer_function.png]]

Es kann konfiguriert werden, ob die Funktion vor oder nach der Transformation aufgerufen wird. Es sind auch beide Optionen möglich.

Sobald ein **Funktionsname** eingegeben wurde, kann durch Klicken auf **Quelltext bearbeiten** der Quelltext der Funktion eingegeben werden. 

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transform/transformer_function_code.png]]

Durch **Kompilieren** kann der Quellcode testweise kompiliert werden. Treten dabei Fehler auf, werden diese im unteren Teil des Fensters angezeigt.

Durch **Änderungen verwerfen** werden alle Änderung am Quelltext seit dem Öffnen des Dialogs rückgängig gemacht.

Durch **Übernehmen** werden die Änderungen übernommen und der Dialog geschlossen. Vorher wird der Quelltext testweise kompiliert. Treten dabei Fehler auf, wird der Dialog nicht geschlossen.

## Berechtigungen ##

Die Ausführung von Transformationen kann auf bestimmte Rollen eingeschränkt werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transform/transformer_permissions.png]]

Solange noch keine Berechtigungen vergeben wurden, sind alle Rollen berechtigt.