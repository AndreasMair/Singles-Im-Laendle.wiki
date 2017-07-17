Welcome to the Singles-Im-Laendle wiki!

Hier entsteht ein Grundgerüst für jede aktuell gängige Webapplikation am Beispiel Singles-im-Laendle.de

Datenbank: MYSQL
Datenbank-Klassen: Lucene
Datenbank-Sicherheit: PDO

Entwicklungssprache Serverseitig: PHP
Entwicklungssprache Clientseitig: Javascript

Frontent: künftig Bootstrap 4, bisher Dojo

Step 1: Datenbankzugriffsschicht
1.1 Zunächst werden Klassen mittels Lucene erstellt.
1.2 Diese werden zur Sicherheit mit PDO gesichert.
1.3 Anschliessend werden bestehende Datenbankzugriffsschicht ausgetauscht, die bestehenden PHP-Funktionen ersetzt.
1.4 Die Datenbankzugriffsschicht soll über eine json.php?json=getDatenXYZ angeseuert werden und die Daten über einen JSON Request zurückgegeben werden. Hintergrund ist, dass Native Apps mit diesem JSON Daten auch kommunizieren kann, so dass sowohl Bootstrap, wie auch Native Apps über denselben Weg Daten bekommen.

Step 2: Client a) Bootstrap
2.1 Aus verschiedenen Boostrap Templates wird das Layyout der Seite festgelegt.
    Einige nützliche Templates wurde hier bereits hochgeladen.

Step 3: Ajax
3.1 Prinzipiell soll die Seite Ajax nutzen, d.h. bestimmte Teile der Seite werden mittels Ajax ausgetausch ohne dass die gesamt Seite neu geladen werden muss. Ein Beispiel für Ajax (in einer Bootstrap Seite) ist bereits hochgeladen. 
Hier muss entschieden werden, welche Teile der Seite über Ajax geladen werden und welche nicht.

Step 4: Native Apps --> Stufe 2
4.1 Android
4.2 IOs







