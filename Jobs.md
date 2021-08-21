* [Einleitung](#einleitung)
* [Job erstellen](#job-erstellen)
* [Job bearbeiten](#job-bearbeiten)

## Einleitung

Mit Hilfe von Jobs könnnen Funktionalitäten zeitgesteuert in bestimmten Intervallen aufgerufen werden, z.B. jeden Tag um 0:00 Uhr. Zusätzlich können Jobs auch manuell gestartet werden.

Jobs stellen eigene Java-Klassen dar, die das Interface `Job` implementieren und deren `execute` Methode zeitgesteuert oder manuell aufgerufen wird.

## Job erstellen

Unter dem Menüpunkt Administration / Jobs wird über die Schaltfläche **Neuer Job** eine neuer Job erstellt.

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/task/task_create.png]]

## Job bearbeiten

[[https://raw.githubusercontent.com/euu-rocks/seed/main/src/main/wiki/task/task_edit.png]]

Der **Name** bezeichnet den eindeutigen Namen der Entitiät. Bestimmte Buchstaben wie z.B. Sonderzeichen dürfen nicht Bestansteil eines Tabellennamens sein. Intern wird deshalb ein gefilteter Name verwendet.

Die **Startzeit** bezeichnet das Datum und die Zeit der ersten Ausführung des Jobs.

Das **Intervall** bezeichnet die Zeitspanne, nach der der Job erneut ausgeführt wird. Alternativ kann auch ein **[[Cron-Ausdruck|https://www.freeformatter.com/cron-expression-generator-quartz.html]]** angegeben werden.

Jobs können **aktiv** oder inaktiv sein. Inaktive Jobs werden nicht durch die Zeitsteuerung gestartet, können aber manuell über die Schaltfläche **Start** aufgerufen werden. 

### Job - Läufe

Jede Ausführung eines Jobs wird im Reiter **Job-Läufe** protokolliert. Dabei wird die Start- und Endzeit des Jobs sowie das Ergebnis vermerkt. Zusätzliche Log-Ausgaben des Jobs werden beim Anklicken des Job-Laufs rechts unter **Logs** dargestellt.  


