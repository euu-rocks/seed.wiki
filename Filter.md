* [Einleitung](#einleitung)
* [Filter erstellen](#filter-erstellen)
* [Filterkriterien](#filterkriterien)
* [HQL-Abfrage](#hql-abfrage)

## Einleitung ##

Filter dienen dazu eine Menge von Entitäten durch die Angabe von Filterkriterien einzuschränken. Filter können entweder durch die explizite Angabe von [Filterkriterien](#filterkriterien) oder über eine [HQL-Abfrage](#hql-abfrage) definiert werden.

Filter können in Formularen, über den REST-Service und in [[Callback-Funktionen|Entitäten#callback-funktionen]] über die API verwendet werden.

## Filter erstellen ##

Unter dem Menüpunkt Administration / Entitäten / Filter wird über die Schaltfläche **Neuer Filter** ein neuer Filter erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/filter/filter_create.png]]

Im anschließenden Dialog muß eine **Entität** gewählt werden, für die der Filter erstelt werden soll.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/filter/filter_create_dialog.png]]

Über die Option **HQL-Direkteingabe** wird der Filter über die Angabe einer [HQL-Abfrage](#hql-abfrage) statt über Filterkriterien definiert.

## Filterkriterien ##

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/filter/filter_criteria.png]]

Das **Feld** bezeichnet das Entitäten-Feld, das mit einem bestimmten Wert verglichen werden soll.

Der **Operator** bezeichnet die Art des Vergleichs.

Der **Wert** bezeichnet den Vergleichswert. Die Art des Wertes und damit das Eingabefeld sind vom Datentyp des **Feldes** abhängig. 

## HQL-Abfrage ##

**HQL** ist die [Abfragesprache](https://docs.jboss.org/hibernate/orm/3.3/reference/en/html/queryhql.html) des Hibernate-Frameworks. Über HQL-Abfragen können komplexere Abfragen als über [Filterkriterien](#filterkriterien) definiert werden. Dieses Beispiel ist jedoch nur ein Equivalent zur [Filterkriterien](#filterkriterien)-Definition.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/filter/filter_hql.png]]

