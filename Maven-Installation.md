ifndef::imagesdir[:imagesdir: images]

= Howto: Maven Installation

https://maven.apache.org/download.html

Die Binary zip archive datei wählen

Laufwerk C:\opt wählen-->neuer Ordner "Maven" erstellen.
Den Maven Download von Downloads in den neu erstellten "Maven" Ordner kopieren
(alle Programme zur Entwicklungszwecken in den opt Ordner)


Pfad Variable anpassen über "Umgebungsvariablen bearbeiten"->Neu->folgenden Pfad eingeben (>C:\opt\apache-maven-3.8.5\bin<). Je nach vorhandener Maven Version muss der Pfad angepasst werden.

Umgebungsvariable anpassen:
[[https://raw.githubusercontent.com/wiki/euu-rocks/seed/external-tools-howtos/maven-installieren/11.PNG]]

Kontrolle Maven: cmd neu starten und "mvn -v" eingeben

Prüfung der erfolgreichen Maven-Installation:
[[https://raw.githubusercontent.com/wiki/euu-rocks/seed/external-tools-howtos/maven-installieren/12.PNG]]
