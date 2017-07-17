Welcome to the Singles-Im-Laendle wiki!

Hier entsteht ein Grundgerüst, das Konzept für jede aktuell gängige Webapplikation am Beispiel Singles-im-Laendle.de

Entwicklungsumgebung phpstorm: https://www.jetbrains.com/phpstorm/
Sourcen:                       https://github.com/AndreasMair/Singles-Im-Laendle/src

Step 1: Datenbankzugriffsschicht
Datenbank bleibt solange MYSQL, bis es nimmer geht, evtl. durch Indexierung wie elasticsearch erweitert. Aktuell haben wir aber kein Performacneproblem und das soll auch so bleiben.

1.1 Zunächst werden Klassen mittels Lucene erstellt.
Datenbank-Klassen: Lucene      http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/tutorials/getting-started.html
1.2 Diese werden zur Sicherheit mit PDO gesichert.
Datenbank-Sicherheit: PDO      https://www.php-einfach.de/mysql-tutorial/crashkurs-pdo/ 

1.3 JSON: Die Datenbankzugriffsschicht soll über eine json.php?json=getDatenXYZ angeseuert werden und die Daten über einen JSON Request zurückgegeben werden. Hintergrund ist, dass Native Apps mit diesem JSON Daten auch kommunizieren kann, so dass sowohl Bootstrap, wie auch Native Apps über denselben Weg Daten bekommen.

2: Frontent: künftig Bootstrap 4, bisher Dojo
2.1 Bootstrap
2.1.1 Templates: Aus verschiedenen Boostrap Templates wird das Layout der Seite festgelegt.
      Einige nützliche Templates wurde hier bereits hochgeladen. Wir wollen diese in V4 verwenden.
modern-business     https://startbootstrap.com/template-overviews/modern-business/
Echt super, aber kostenpflicht ist die folgendes Template Inspinia, aber dahin soll es gehen, idealerweise ohne Kosten: 
Diese hat einen Email-Client im Bauch.
Inspinia            https://wrapbootstrap.com/theme/inspinia-responsive-admin-theme-WB0R5L90S

3: Ajax
3.1 Prinzipiell soll die Seite Ajax nutzen, d.h. bestimmte Teile der Seite werden mittels Ajax ausgetausch ohne dass die gesamt Seite neu geladen werden muss. Ein Beispiel für Ajax (in einer Bootstrap Seite) ist bereits hochgeladen. 
Hier muss entschieden werden, welche Teile der Seite über Ajax geladen werden und welche nicht.
siehe https://github.com/AndreasMair/Singles-Im-Laendle/ajax

4: Native Apps --> Stufe 2 --> wir starten mit Boostrap, also einer responsive und mobile first Lösung. 
4.1 Android
4.2 IOs







