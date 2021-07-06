* [Einleitung](#einleitung)
* [Datenbankelement erstellen](#datenbankelement-erstellen)
* [Datenbankelement bearbeiten](#datenbankelement-bearbeiten)

## Einleitung ##

Datenbankelemente dienen dazu, spezielle Funktionalitäten innerhalb der Datenbank zu definieren. Dazu zählen Views, Funktionen, Prozeduren und Trigger. Diese können dann z.B. in Abfragen verwendet werden.

## Datenbankelement erstellen ##

Unter dem Menüpunkt Administration / Datenbankelemente wird über die Schaltfläche **Neues Datenbankelement** ein neues Datenbankelement erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/dbobject/dbobject_create.png]]

Im anschließenden Dialog muß der Typ des Datenbankelements gewählt werden. Unterstützt werden Views, Funktionen, Prozeduren und Trigger.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/dbobject/dbobject_create_dialog.png]]

## Datenbankelement bearbeiten ##

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/dbobject/dbobject_edit.png]]

Der **Name** bezeichnet den eindeutigen Namen des Datenbankelements.

Bestimmte Zeichen wie z.B. Sonderzeichen dürfen nicht Bestansteil eines Namens sein. Deshalb wird ein **interner Name** verwendet, aus dem diese Zeichen entfernt oder umgewandelt werden. Wie im Screenshot zu sehen werden Leerzeichen z.B. in Unterstriche umgewandelt.

Im Reiter **SQL-Ausdruck** erfolgt die Definition des eigentlichen Datenbankelements. Im dargestellten Beispiel einer View wird nur die zu Grunde liegende SQL-Abfrage ohne den Ausdruck ``CREATE VIEW`` angegeben.


[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/dbobject/dbobject_edit_function.png]]

Im Gegensatz dazu muß bei Funktionen, Prozeduren und Triggern jedoch der **komplette SQL-Ausdruck** zum Erzeugen des Elements angegeben werden, wie im abgebildeten Beispiel.








