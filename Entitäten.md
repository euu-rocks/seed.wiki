## Einleitung

Entitäten sind Datenobjekte, die in einer **Datenbank-Tabelle** gespeichert werden. Sie stehen zusätzlich als generierte **Java-Klassen** zur Verfügung, um sie in Funktionen, Callback-Funktionen oder Jobs über die API anzusprechen. Der Zugriff auf Entitäten kann über einer rollenbasierte Rechteverwaltung eingeschränkt werden.

Entitäten bestehen aus Feldern verschiedener Datentypen, die wiederum Feldgruppen zugeordnet werden können. Für jedes Feld können beliebiege Einschränkungen bezüglich Sicht- und Editierbarkeit definiert werden. 

Entitäten können über ein Statusmodell verfügen. Statusmodelle bestehen aus einer Menge von Status und Statusübergängen zwischen diesen. Statusübergänge können benutzerdefinierte Aktionen auslösen. 

Es können zusätzlich benutzerdefinierte Funktionen oder Callback-Functionen definiert werden, die bei bestimmten Ereignissen ausgeführt werden. 
