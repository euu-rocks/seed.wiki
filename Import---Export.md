* [Einleitung](#einleitung)
* [Import/Export erstellen](#import/export-erstellen)
* [Felder](#felder)
* [Einstellungen](#einstellungen)
* [Daten importieren](#daten-importieren)
* [Daten exportieren](#daten-exportieren)

## Einleitung ## 

Über den Import / Export können [[Entitäten|Entitäten]] importiert und exportiert werden. Aktuell wird nur das **CSV**-Format unterstützt.

Es kann ausgewählt werden, welche [Felder](#felder) und in welcher Reihenfolge importiert und exportiert werden sollen.

Zusätzlich könen zahlreiche [Einstellungen](#einstellungen) vorgenommen werden.

## Import/Export erstellen ##

Unter dem Menüpunkt Administration / Entitäten / Import / Export wird über die Schaltfläche **Neuer Import/Export erstellen** eine neue Import/Export-Definition erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transfer/transfer_create.png]]

Im anschließenden Dialog muß eine **Entität** und und ein **Typ** gewählt werden. Aktuell wird nur das CSV-Format unterstützt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transfer/transfer_create_dialog.png]]

## Felder ##

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transfer/transfer_fields.png]]

Per drag&drop können Felder ausgewählt werden und deren Reihenfolge verändert werden.

Um beim Import bestehende Entitäten aktualiseren zu können, muß ein Feld als **Identifizierer** markiert werden.
Es können nur eindeutige Felder als Identifizierer verwendet werden. 

## Einstellungen ##

Die Formatierung der Export-Datei kann über zahlreiche Einstellungen angepasst werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transfer/transfer_settings.png]]

Als **Separator** wird standardmäßig ein Komma verwendet.

## Daten importieren ##

Nachdem die Import / Eport - Definition gespeichert wurde, können Objekte über die Schaltfläche **Importieren** importiert werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transfer/transfer_import.png]]

Durch die Option **alles oder nichts importieren** werden alle Objekte in einer Transaktion importiert. Tritt bei einem Objekt ein Fehler auf, werden alle Objekte wieder verworfen. Ist die Option deaktiv, werden nur fehlerhafte Objekte verworfen.

Wenn die Option **neue Objekte anlegen** aktiv ist, werden Objekte, die aktuell noch nicht im System vorhanden sind, neu angelegt.

Wenn die Option **vorhandene Objekte aktualiseren** aktiv ist, werden Objekte, die bereits im System vorhanden sind, mit den Daten aus der Import-Datei aktualisert.

Wenn die Option **Callback-Funktionen ausführen** gewählt ist, werden alle aktiven Callback-Funktionen der Enität ausgeführt, sofern vorhanden. Ist die Option deaktiv, werden die Objekte direkt in die Datenbank geschrieben.


[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transfer/transfer_import_result.png]]

Nach dem Import wird eine Übersicht über das Ergebnis angezeigt.

## Daten exportieren ##

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/transfer/transfer_export.png]]

Über die Schaltfläche **Exportieren** können alle Objekte über einen File-Download exportiert werden.






 

