* [Einleitung](#einleitung)
* [REST-Service](#rest-service-erstellen)
* [REST-Service bearbeiten](#rest-service-bearbeiten)
* [Funktionen](#funktionen)
* [Berechtigungen](#berechtigungen)

## Einleitung

REST-Services bestehen aus benutzerdefinierten Funktionen, die über ein Mapping per HTTP-Request aufgerufen werden können.
Der [Zugriff](#berechtigungen) auf REST-Services kann über eine rollenbasierte Rechteverwaltung eingeschränkt werden.

//TODO: vordefinierte Services

## REST-Service erstellen

Unter dem Menüpunkt Administration / REST-Services wird über die Schaltfläche **Neuer REST-Service** ein neuer REST-Service erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_create.png]]

## REST-Service bearbeiten ##

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_edit.png]]

Der **Name** bezeichnet den eindeutigen Namen des REST-Service.

Das **Mapping** bezeichnet den Pfad-Bestandteil, unter dem der Service aufgerufen werden kann.
Wird kein Mapping angegeben, wird dieses aus dem Namen abgeleitet.

## Funktionen ##

Funktionen stellen eigenständige Java-Klassen dar, die das Interface `RestFunction` implementieren und deren `call` Methode bei bei einem HTTP-Request, der dem angegebenen Mapping entspricht, aufgerufen wird.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_function.png]]

Die **HTTP-Methode** definiert, ob die Funktion per GET oder POST aufgerufen werden soll.

Der **Name** bezeichnet den eindeutigen Namen der Funktion. Da der Name auch als Name der Klasse verwendet wird, dürfen bestimmte Buchstaben wie z.B. Sonderzeichen nicht Bestansteil des Namen sein. Intern wird deshalb ein gefilteter Name verwendet.

Das **Mapping** bezeichnet den Pfad-Bestandteil, unter dem die Funktion aufgerufen werden kann.
Wird kein Mapping angegeben, wird dieses aus dem Namen abgeleitet.

Durch Anklicken von **Quelltext bearbeiten...** öffnet sich ein Dialog zur Eingabe des Quelltexts der Funktion.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_function_code.png]]


## Berechtigungen ##

Der Zugriff auf REST-Services kann auf bestimmte Rollen eingeschränkt werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_permission.png]]
