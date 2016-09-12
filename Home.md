Die Anwendung "**Jupitermonde**" ist dazu gedacht, Datenblätter unterschiedlicher Kategorien zu verwalten. Der Anwender definiert ein "Formular" durch einen Formularnamen und Felder. Die Felder haben wieder um eine Bezeichnung, können Listen oder Einzelwertfelder sein.Darüber hinaus kannder Anwender entscheiden, ob das Feld in Listendarstellungen angezeigt werden soll oder nicht. Mit Hilfer dieser selbsterstellten Formulare legt der Anwender passende Datensätze an. Alternativ kann er CSV-Daten importieren.

# Beispiel
Der Anwender legt ein Formular mit der Bezeichnung "Buch" an und ordner diesem die Felder "Titel", "Autoren" und "Seiten" zu. "Titel" und "Autoren" sollen bei Auflistungen angezeigt werden, "Seiten" dagegen nicht. Während "Titel" und "Seiten" Einzelwertfelder sind, ist "Autoren" ein Feld, das mehrere Einträge enthalten kann. Es folgen Beispieldatensätze, die anhand des Formulars erzeugt hätten sein können:

Erstes Buch:

* Titel: "Faust I"
* Autoren: "J. W. v. Goethe"
* Seiten: "123"



Zweites Buch:

* Titel: "Grimms Märchen"
* Autoren: "J. Grimm", "W. Grimm"
* Seiten: "12345"

# Anforderungen
* couchdb installieren
* couchdb-Datenbank anlegen (Name ist beliebig wählbar)
* Dokument mit Namen "app" in couchdb-Datenbank anlegen
* HTML-Dokumente aus dem Repository nach "var _dbName = " durchsuchen und den gewählten Datenbanknamen eintragen
* HTML-Dokumente als Anhang des couchdb-Dokuments "app" hochladen
* beliebiges HTML-Dokument aufrufen und Anwendung benutzen