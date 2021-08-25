* [Einleitung](#einleitung)
* [Abfrage erstellen](#abfrage-erstellen)
* [Abfrage bearbeiten](#abfrage-bearbeiten)
* [Parameter](#parameter)

## Einleitung

Mit Hilfe von Abfragen können beliebig komplexe Datenbank-Abfragen definiert werden. Diese können dann in Reports verwendet und in Funktionen und [[Jobs|Jobs]] aufgerufen werden. Abfragen können über [Parameter](#parameter) gesteuert werden.

## Abfrage erstellen

Unter dem Menüpunkt Administration / Abfragen wird über die Schaltfläche **Neue Abfrage** eine neue Abfrage erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/datasource/datasource_create.png]]

## Abfrage bearbeiten

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/datasource/datasource_edit.png]]

Der **Name** bezeichnet den eindeutigen Namen der Abfrage.

Der **SQL-Ausdruck** bezeichnet das SQL SELECT-Statement. 
Parameter werden durch geschweifte Klammern gekennzeichnet, im konkreten Beispiel `{Benutzername}`.  

## Parameter

Mit Hife von Parametern können Abfragen eingeschränkt werden. 
Im konkreten Beispiel werden die Rollen des Benutzers angezeigt, der als Parameter mit dem Namen Benutzername übergeben wird.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/datasource/datasource_parameter.png]]

Der **Name** bezeichnet den eindeutigen Namen des Parameters.

Der **Datentyp** bezeichnet den Datentyp des Parameters.

Im SQL-Ausdruck wird an Stelle des Parameterwerts der Parametername in geschweiften Klammern geschrieben, im konkreten Beispiel `{Benutzername}`. 
