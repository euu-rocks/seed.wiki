* [Einleitung](#einleitung)
* [Import/Export erstellen](#import/export-erstellen)
* [Felder](#felder)
* [Einstellungen](#einstellungen)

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

