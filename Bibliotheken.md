* [Einleitung](#einleitung)
* [Bibliothek erstellen](#bibliothek-erstellen)
* [Bibliothek bearbeiten](#bibliothek-bearbeiten)

## Einleitung

Bibliotheken entsprechen JAR-Dateien, die dem Classpath des Compilers hinzugefügt werden. Diese können dann in Funktionen, Jobs und Quelltexten verwendet werden.

## Bibliothek erstellen

Unter dem Menüpunkt Administration / Quellcode / Bibliotheken wird über die Schaltfläche **Neue Bibliothek** eine neue Bibliothek erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/customcode/customlib_create.png]]

## Bibliothek bearbeiten

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/customcode/customlib_edit.png]]

Der **Name** bezeichnet den eindeutigen Namen der Bibliothek.

Über die Pfeil-Schaltfläche der **Datei** kann eine JAR-Datei hochgeladen werden. Über die Kreuz-Schaltfläche wird die Datei wieder entfernt. Wenn noch kein Name angegeben wurde, wird dieser aus dem Dateinamen der JAR-Datei extrahiert. 

Die **Reihenfolge** bezeichnet eine optionale Zahl, die die Reihenfolge der Definition der Bibliotheken bestimmt. Dies ist wichtig, wenn einige Bibliotheken von anderen Bibliotheken abhängen. Je kleiner die Zahl, desto früher wird die Bibliothek dem Classpath hinzugefügt.


