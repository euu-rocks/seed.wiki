* [Einleitung](#einleitung)
* [REST-Service](#rest-service-erstellen)
* [REST-Service bearbeiten](#rest-service-bearbeiten)
* [REST-Service aufrufen](#rest-service-aufrufen)
* [Funktionen](#funktionen)
* [Berechtigungen](#berechtigungen)
* [System REST-Services](#system-rest-services)
* [Objekt-Service](#objekt---service)

## Einleitung

REST-Services bestehen aus benutzerdefinierten [Funktionen](#funktionen), die über ein Mapping per HTTP-Request aufgerufen werden können.
Der [Zugriff](#berechtigungen) auf REST-Services kann über eine rollenbasierte Rechteverwaltung eingeschränkt werden.

Neben den benutzerdefinierten Services stehen auch vordefinierte [System REST-Services](#system-rest-services) zur Verfügung. Zur Abfrage konkreter Objekte dient der [Objekt-Service](#objekt---service) 

## REST-Service erstellen

Unter dem Menüpunkt Administration / REST-Services wird über die Schaltfläche **Neuer REST-Service** ein neuer REST-Service erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_create.png]]

## REST-Service bearbeiten ##

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_edit.png]]

Der **Name** bezeichnet den eindeutigen Namen des REST-Service.

Das **Mapping** bezeichnet den Pfad-Bestandteil, unter dem der Service aufgerufen werden kann.
Wird kein Mapping angegeben, wird dieses aus dem Namen abgeleitet.

## REST-Service aufrufen ##

Alle REST-Service Aufrufe beginnen mit dem Pfad `/seed/rest`. 
Darauf folgt das Service-Mapping sowie das Funktions-Mapping. Alle weiteren Pfad-Bestandteile werden als Parameter der Funktion interprepiert.

Beispiel: `/seed/rest/<service-mapping>/funktions-mapping>/parameter1/parameter2`

Es können beliebig viele Parameter übergeben weden.

Informationen zum Aufruf von [System REST-Services](#system-rest-services) finden Sie [hier](#system-rest-services).

## Funktionen ##

Funktionen stellen eigenständige Java-Klassen dar, die das Interface `RestFunction` implementieren und deren `call` Methode bei einem HTTP-Request, der der angegebenen Http-Methode und Mapping entspricht, aufgerufen wird.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_function.png]]

Die **HTTP-Methode** definiert, ob die Funktion per GET oder POST aufgerufen werden soll.

Der **Name** bezeichnet den eindeutigen Namen der Funktion. Da der Name auch als Name der Klasse verwendet wird, dürfen bestimmte Buchstaben wie z.B. Sonderzeichen nicht Bestansteil des Namen sein. Intern wird deshalb ein gefilteter Name verwendet.

Das **Mapping** bezeichnet den Pfad-Bestandteil, unter dem die Funktion aufgerufen werden kann.
Wird kein Mapping angegeben, wird dieses aus dem Namen abgeleitet.

Durch Anklicken von **Quelltext bearbeiten...** öffnet sich ein Dialog zur Eingabe des Quelltexts der Funktion.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_function_code.png]]

Durch **Kompilieren** kann der Quellcode testweise kompiliert werden. Treten dabei Fehler auf, werden diese im unteren Teil des Fensters angezeigt.

Durch **Änderungen verwerfen** werden alle Änderung am Quelltext seit dem Öffnen des Dialogs rückgängig gemacht.

Durch **Übernehmen** werden die Änderungen übernommen und der Dialog geschlossen. Vorher wird der Quelltext testweise kompiliert. Treten dabei Fehler auf, wird der Dialog nicht geschlossen.

## Berechtigungen ##

Der Zugriff auf REST-Services kann auf bestimmte Rollen eingeschränkt werden.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/rest/rest_permission.png]]

Solange noch keine Berechtigungen vergeben wurden, sind alle Rollen berechtigt.

## System REST-Services ##

Folgende System REST-Services stehen zur Verfügung:

### Entity - Service ###

Der Entity-Service liefert Informationen über die Metadaten von Entitäten.

| Meth. | URL                      |Parameter      | Beschreibung |
|-------|--------------------------|---------------|--------------|
| GET   | `/seed/rest/entity`      |               | liefert Liste der Metadaten aller Entitäten |
| GET   | `/seed/rest/entity/<id>` | `<id>` = ID der Entität | liefert Metadaten einer Entität |

### Filter - Service ###

Der Filter-Service liefert Informationen über die Metadaten von Filtern.

| Meth. | URL                      |Parameter      | Beschreibung |
|-------|--------------------------|---------------|--------------|
| GET   | `/seed/rest/filter`      |               | liefert Liste der Metadaten aller Filter |
| GET   | `/seed/rest/filter/<id>` | `<id>` = ID des Filters | liefert Metadaten eines Filters |

### Transformations - Service ###

Der Transformations-Service liefert Informationen über die Metadaten von Transformtionen.

| Meth. | URL                      |Parameter      | Beschreibung |
|-------|--------------------------|---------------|--------------|
| GET   | `/seed/rest/transform`   |               | liefert Liste der Metadaten aller Transformationen |
| GET   | `/seed/rest/transform/<id>` | `<id>` = ID der Transformation | liefert Metadaten einer Transformation |

### Job - Service ###

Der Job-Service liefert Informationen über die Metadaten von Jobs. Zusätzlich besteht die Möglichkeit, einen Job per REST-Aufruf zu starten.

| Meth. | URL                      |Parameter      | Beschreibung |
|-------|--------------------------|---------------|--------------|
| GET   | `/seed/rest/job`          |               | liefert Liste der Metadaten aller Jobs |
| GET   | `/seed/rest/job/<id>`     | `<id>` = ID des Jobs | liefert Metadaten eines Jobs |
| POST  | `/seed/rest/job/<id>/run` | `<id>` = ID des Jobs | startet Job mit der angegebenen ID |

### Objekt - Service ###

Der Objekt-Service liefert Entitäten-Objekte. Zusätzlich können Filter, Funktionen und Transformationen angewendet sowie Statusübergänge durchgeführt werden. Das Löschen einzelner Objekte ist ebenso möglich.

| Methode| URL                       |Parameter                    | Beschreibung |
|-------|---------------------------|-----------------------------|--------------|
| GET   | `/seed/rest/object/<name>`| `<name>` = Name der Entität | liefert Liste aller Objekte einer Entität mit dem angegebenen Entitäten-Namen |
| GET   | `/seed/rest/object/<name>/<id>`| `<name>` = Name der Entität<br/> `<id>` = ID des Objekts | liefert das Objekt mit dem angegebenen Entitäten-Namen und der angegebenen ID|
| GET   | `/seed/rest/object/<name>/filter/<id>`| `<name>` = Name der Entität<br/> `<id>` = ID des Filters | liefert Liste aller Objekte mit dem angegebenen Entitäten-Namen, gefiltert durch den Filter mit der angegebenen ID|
| POST  | `/seed/rest/object/<name>`| `<name>` = Name der Entität | erstellt ein neues Objekt der Entität mit dem angegebenen Namen |
| POST  | `/seed/rest/object/<name>/<id>`| `<name>` = Name der Entität<br/> `<id>` = ID des Objekts | aktualisiert das Objekt mit dem angegebenen Entitäten-Namen und der angegebenen ID| 
| POST  | `/seed/rest/object/<name>/<id>/status/<statusid>`| `<name>` = Name der Entität<br/> `<id>` = ID des Objekts<br/> `<statusid>` = ID des Status | führt Statusübergang des Objekts mit dem angegebenen Entitäten-Namen und der Objekt-ID in den Status mit der angegebenen Status-ID durch |
| POST  | `/seed/rest/object/<name>/<id>/transform/<transformid>`| `<name>` = Name der Entität<br/> `<id>` = ID des Objekts<br/> `<transformid>` = ID der Transformation | liefert das Ergebnis der Transformation mit der angegebenen Transformations-ID des Objekts mit dem angegebenen Entitäten-Namen und der Objekt-ID|
| POST  | `/seed/rest/object/<name>/<id>/function/<functionid>`| `<name>` = Name der Entität<br/> `<id>` = ID des Objekts<br/> `<functionid>` = ID der Funktion | liefert das Ergebnis der Funktion mit der angegebenen Funktions-ID des Objekts mit dem angegebenen Entitäten-Namen und der Objekt-ID. **Hinweis:** Bei der Callback-Funktion muss die Option "bei Benutzeraktion" gewählt sein|
| DELETE| `/seed/rest/object/<name>/<id>`| `<name>` = Name der Entität<br/> `<id>` = ID des Objekts | löscht das Objekt mit dem angegebenen Entitäten-Namen und der angegebenen Objekt-ID.|