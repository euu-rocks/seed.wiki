* [Einleitung](#einleitung)
* [Entität erstellen](#entität-erstellen)
* Entität bearbeiten

## Einleitung

Entitäten sind Datenobjekte, die in einer **Datenbank-Tabelle** gespeichert werden. Sie stehen zusätzlich als generierte **Java-Klassen** zur Verfügung, um sie in Funktionen, Callback-Funktionen oder Jobs über die API anzusprechen. Der Zugriff auf Entitäten kann über eine rollenbasierte Rechteverwaltung eingeschränkt werden.

Entitäten bestehen aus Feldern verschiedener Datentypen, die wiederum Feldgruppen zugeordnet werden können. Für jedes Feld können beliebiege Einschränkungen bezüglich Sicht- und Editierbarkeit definiert werden. 

Entitäten können über ein Statusmodell verfügen. Statusmodelle bestehen aus einer Menge von Status und Statusübergängen zwischen diesen. Statusübergänge können benutzerdefinierte Aktionen auslösen. 

Es können zusätzlich benutzerdefinierte Funktionen oder Callback-Functionen definiert werden, die bei bestimmten Ereignissen ausgeführt werden.

## Entität erstellen

Unter dem Menüpunkt Administration / Entitäten wird über die Schaltfläche **Neue Entität** eine neue Entität erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/entity/create_entity.png]]

Im anschließenden Dialog muß ein **Name** für die Entität gewählt werden. Zusätzlich kann durch die Option **automatisches Formaular** ein Formular zur Anzeige und Bearbeitung der Entität erzeugt werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/entity/entity_create_dialog.png]]

Über die Schaltfläche **Neues Feld** werden neue Felder angelegt. 
Nachdem alle Felder angelegt wurden wird die Entität über die Schaltfläche **Speichern** gespeichert.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/entity/entity_edit.png]]

## Entität bearbeiten ##

Der **Name** bezeichnet den eindeutigen Namen der Entitiät.

## Felder ##

### Datentypen ###