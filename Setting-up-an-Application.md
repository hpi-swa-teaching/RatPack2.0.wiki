# Setting up an Application

Man kann im Control-Panel mit Strg-A eine Application auswählen. Dabei stehen die RpApplication und alle ihre Kind-Klassen zur auswahl. Für eine App wird nun noch ein Name benötigt und ein Port benötigt, auf welchen man von außen zugreifen kann. Mit rechts Klick auf die App kann man sich nun alle verfügbaren Funktionen und Shortcuts angucken. Mit Strg-x löscht man die ausgewählte Instanz der App, mit Strg-r löscht man alle Instanzen aller Apps.

# Setting up a Model

Ein Model, welches von unserer App verwendet werden kann muss von der Klappe RPModel erben. Zusätzlich dazu müssen alle Subclass-Responsebilities von RPModel in der Klasse erfüllt werden. Das sind zum einen die refClass - die Klasse in Squak, von welcher Objekte gespeichert und nach außen gegeben werden sollen - , die dataTypes - die Datentypen der zuspeichernden Variablen der RefClass - , defaultValues - default Values für die Variablen - und tableName - den Namen der Tabelle in der die Objekte gespeichert werden sollen.
Ein Model kann man bei einer App mit Strg-n hizufügen und mit Strg-d wieder entfernen. Es können nur die Kindklassen von RPModel als Model hinzugefügt werden.

# Setting up an Object

Ein Object kann mit Strg-o hizugefügt werden. Es muss dann ein vorhandenes Model ausgewählt werden, auf welchem dies angelegt werden soll und dann kann man die Variablen setzen, standardmäßig die default Values.
Gelöscht werden kann es mit Strg-i.