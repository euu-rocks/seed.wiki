* [Einleitung](#einleitung)
* [Report erstellen](#report-erstellen)
* [Report bearbeiten](#report-bearbeiten)
* [Report ausführen](#report-ausführen)
* [Berechtigungen](#berechtigungen)

## Einleitung

Mit Hilfe von Reporten können die Ergebnisse von [[Abfragen|Abfragen]] als Dateien exportiert werden. Ein Report kann mehrere Abfragen enthalten. Der [Zugriff](#berechtigungen) auf Reporte kann über eine rollenbasierte Rechteverwaltung eingeschränkt werden.

## Report erstellen

Unter dem Menüpunkt Administration / Reporte wird über die Schaltfläche **Neuer Report** ein neuer Report erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/report/report_create.png]]

## Report bearbeiten

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/report/report_edit.png]]

Der **Name** bezeichnet den eindeutigen Namen des Reports.

Im Tab **Abfragen** können [[Abfragen|Abfragen]] zum Report hinzugefügt werden.

## Report ausführen

Unter dem Menüpunkt Reporte können Reporte, für die der Benutzer [berechtigt](#berechtigungen) ist, ausgeführt werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/report/report_generate.png]]

Über die Schaltfläche **Report erzeugen** wird der Report erzeugt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/report/report_format.png]]

Im anschließenden Dialog muß ein **Format** für den Report gewählt werden. Zur Verfügung stehen Excel und PDF.

Falls der Report [[Abfragen|Abfragen]] mit Parametern enthält, muß für jeden Parameter ein Wert angegeben werden.

Der Name einer Spalte im Report kann über den Aliasnamen der Spalte im SQL-Ausdruck der Abfrage definiert werden.

## Berechtigungen

Der Zugriff auf Reporte kann auf bestimmte Rollen eingeschränkt werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/report/report_permission.png]]

Solange noch keine Berechtigungen vergeben wurden, sind alle Rollen berechtigt.



