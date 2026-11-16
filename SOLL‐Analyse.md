# SOLL-Analyse
## Nutzergruppen
Das System richtet sich an zwei wesentliche Nutzergruppen:

Schülerinnen und Schüler, die Datenbankaufgaben bearbeiten, Lösungen erstellen und diese überprüfen lassen.

Lehrkräfte, die Lösungen verwalten, bewerten, dokumentieren und das System langfristig für Unterrichts- und Arbeitsprozesse einsetzen.

## Schüler
### Erstellen von Inhalten auf Basis einer verbalen Beschreibung
Aus einer verbalen Beschreibung soll zunächst automatisch ein Entity-Relationship-Modell (ERM) erstellt werden können. Als Ergebnis wird eine Datei mit dem entsprechenden ERM-Diagramm ausgegeben. Darüber hinaus soll aus der Beschreibung auch ein Relationenmodell erzeugt werden können, das ebenfalls als Datei mit einem entsprechenden Diagramm ausgegeben wird. Die erzeugten Diagramme sollen außerdem als Bild- oder JSON-Datei exportiert werden können.
Auf Grundlage einer Beschreibung der Nutzerzugangsstruktur soll das System eine SQL-DCL-Datei erstellen können. Ebenso soll aus einer prosaförmigen Beschreibung eines Datenbankabfragesachverhalts eine passende SQL-Abfrage generiert werden. Diese Datei soll direkt in ein Datenbankmanagementsystem (DBMS) importierbar sein. Ist die Beschreibung nicht eindeutig oder enthält sie unzureichende Informationen, soll das System einen möglichst präzisen Fehlerhinweis ausgeben.

### Prüfung von Vorhandenem
Neben der Erstellung sollen auch bereits vorhandene Modelle geprüft werden können. Für ein ERM  oder Relationenmodell soll das System nach Eingabe einer Bild- oder JSON-Datei korrekte Fehler- und Hinweisinformationen liefern. 

### Erstellen auf Basis eines Modells/Diagramms
Aus einem vorhandenen Relationenmodell soll außerdem eine vollständige Datenbankimplementierung in Form von SQL-DDL erzeugt werden können. Zusätzlich soll aus dem Relationenmodell ein Datenbestand zum Befüllen der Datenbank generiert werden können. Beides soll als SQL-DML-Datei ausgegeben und in ein SQL-DBMS importiert werden können.

### Nutzeroberfläche
Die Nutzeroberfläche soll barrierefrei und auf die jeweiligen Arbeitsprozesse der Schülerinnen und Schüler ausgerichtet sein. Transformationslösungen sollen innerhalb einer dem jeweiligen Schüler zugeordneten Sitzung gespeichert und exportiert werden können.

## Lehrer

### Umsetzung und Arbeit mit Systemen
Die gesamte Anwendung soll lokal auf einem schulischen Barebone betrieben werden können. Die Verarbeitung der Inhalte muss daher auch ohne verfügbare Internetverbindung möglich sein. Für die KI-gestützte Synthese soll eine lokal installierte künstliche Intelligenz eingesetzt werden können. 
Die Benutzeroberfläche für Lehrkräfte sollen Lösungen innerhalb eines dem Lehrer zugeordneten Kontos im Dokumentenverdichter gespeichert, geladen und exportiert werden können. Die langfristige Dokumentation soll dabei als MkDocs-Dokumentation verwaltet werden.
Darüber hinaus soll eine automatische Schnittstelle zum schulischen DBMS vorgesehen werden. SQL-Befehle sollen direkt an das DBMS übergeben und dort ausgeführt werden können. Das Ergebnis beziehungsweise eine entsprechende Meldung soll dem Nutzer als Hinweis angezeigt werden.

### Dokumentation
Die technische und fachliche Dokumentation des Systems soll im Dokumentenverdichter bereitgestellt werden. Sie soll insbesondere den Systemaufbau sowie eine Nutzungsanleitung umfassen und als MkDocs-Dokumentation vorliegen.

### Bewertung von Schülerlösungen
Das System soll außerdem die Möglichkeit bieten, Schülerlösungen mit einem vorgegebenen Erwartungsbild zu vergleichen und automatisiert zu bewerten.
Für Entity-Relationship-Modelle (ERMs), das Relationenmodelle, SQL-Abfragen und erstellte Nutzerzugangsstruktur in Form von SQL-DCL soll das System einen Punktewert sowie eine nachvollziehbare Begründung für die Bewertung ausgeben.
