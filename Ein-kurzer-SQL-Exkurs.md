Generell: SQL und Ruby haben erstmal nichts miteinander zu tun,
allerdings kann man SQL in Ruby nutzen, um sein Programm mit einer Datenbank zu verbinden.

Zum `sqlite_connector`: Die `execute()`-Funktion erwartet in Ruby einen String.
Mit diesem kann alles gemacht werden, was ihr sonst auch mit Strings macht,
also verändern, konkatenieren, ...
Am Ende muss in dem String nur valides SQL stehen, welches dann an die Datenbank gesendet wird.

## `SELECT`: Anfragen, die Werte zurückliefern

Werte werden in SQL über die Anweisung `SELECT` abgefragt, also z.B.

```
SELECT * FROM veranstaltungen;
```

Obige Anfrage sagt SQL: "Gib mir mal alles aus der 'veranstaltungen' Tabelle".
Der `*` ist hier nur die Kurzschreibweise für "alle Spalten", man könnte
die Tabellenspalten also auch alle aufzählen und das gleiche Ergebnis erhalten.

### Aufteilung einer `SELECT`-Anfrage

Eine SELECT-Anfrage kann man sich als EBNF ungefähr so vorstellen:

```
SelectQuery ::= 'SELECT' SpaltenOderStern
                'FROM' Tabellen
                ['INNER JOIN' InnerJoinTabelle 'ON' InnerJoinVergleich]
                ['WHERE' VergleichsKram]
                ['ORDER BY' OrderKram]
                ';'
```

Ich habe jetzt die anderen Nichtterminalsymbole weggelassen, wichtig ist,
dass man die Reihenfolge einhält.
Ein `WHERE`-Abschnitt darf also nicht vor einem `INNER JOIN`-Abschnitt stehen
und Teile des `FROM`-Abschnitts nicht hinter `WHERE`, etc.

`SELECT` und `FROM` müssen immer drin sein, die anderen Teile sind optional

**Wichtig** Im Folgenden schreibe ich die Abschnitte immer in neue Zeilen,
SQL ist das eigentlich vollkommen egal, man kann auch alles in eine lange Zeile schreiben.

### Was kann ich mit `WHERE` machen?

Mit `WHERE` können die Ergebnisse eingegrenzt werden. Hierzu können
entweder abgefragte Spalten miteinander oder einzelne Spalten mit gegebenen Werten
verglichen werden.

In der Präsenzaufgabe haben wir folgendes gemacht:

```ruby
id = gets.to_i
veranst_dozenten = db.execute("SELECT *
                               FROM veranstaltungen
                               WHERE dozent_id = " + id.to_s + ";")
```

Hier vergleichen wir den Inhalt der Spalte "dozent_id" aus der Tabelle "veranstaltungen" mit einem festen Wert, nämlich der ID, die wir vorher abfragen.

Wollte ich mir nur Veranstaltungen ausgeben lassen, bei der der Dozent
die gleiche ID hat wie die Veranstaltung (wichtig: keinerlei praktischer Nutzen),
könnte ich einfach die Spalten vergleichen:

```sql
SELECT *
FROM veranstaltungen
WHERE id = dozenten_id;
```

#### `WHERE` mit mehreren Bedingungen

`WHERE` kann man sich auch als Funktion vorstellen, die am Ende einfach
einen Boolschen Wert ausrechnet. Aus dem Grund können auch die normalen
Boolschen Operationen wie && und || verwendet werden, in SQL
heißen diese allerdings `AND` und `OR`.

```sql
SELECT *
FROM veranstaltungen
WHERE id = dozenten_id AND art = 'Vorlesung';
```

#### Welche Spalten können im `WHERE` benutzt werden?

Sobald man eine Spalte einer Tabelle mit etwas vergleiche möchte, muss
diese Tabelle entweder im `FROM` oder im `INNER JOIN`-Teil vorkommen.
Ansonsten weiß die Datenbank nicht, was ihr meint.

```sql
  SELECT *
  FROM veranstaltungen
  WHERE dozenten.id = 5;
```

Hier wird die Dozententabelle im `WHERE`-Bereich benutzt, kommt
aber sonst gar nicht in der Anfrage vor - und die Datenbank wird einen
Fehler werfen.

Korrekt wäre also:
```sql
  SELECT *
  FROM veranstaltungen, dozenten
  WHERE dozenten.id = 5;
```

Über einen `INNER JOIN` (siehe unten):

```sql
  SELECT *
  FROM veranstaltungen
  INNER JOIN dozenten ON veranstaltungen.dozent_id = dozenten.id
  WHERE dozenten.id = 5;
```

### `INNER JOINS`

Wollten wir Werte aus zwei Tabellen abfragen, die irgendwie zusammenhängen, könnten
wir das wie eben beschrieben auch einfach über `WHERE` machen, also z.B.
Veranstaltungen mit den Dozenten:

```sql
SELECT veranstaltungen.id, veranstaltungen.name, dozenten.name
FROM   veranstaltungen, dozenten
WHERE  veranstaltungen.dozent_id = dozenten.id;
```

Was hier nicht so schön ist, ist, dass die Datenbank tatsächlich erstmal alle
möglichen Kombinationen der beiden Tabellen sucht (also das Kreuzprodukt)
und erst danach alle durchgeht, um die Bedingung zu überprüfen.

Mit der Anweisung `INNER JOIN` kann man der Datenbank sagen, dass sie zwei
Tabellen auf eine bestimmte Weise verknüpfen soll.

```sql
SELECT veranstaltungen.id, veranstaltungen.name, dozenten.name
FROM veranstaltungen
INNER JOIN dozenten ON dozenten.id = veranstaltungen.dozent_id;
```

**Merke**: Die `dozenten`-Tabelle musste nun nicht mehr im `FROM`-Teil auftauchen,
da sie über den `INNER JOIN` hinzugefügt wird.

### `ORDER BY`: Reihenfolge der zurückgegebenen Werte

Mit `ORDER BY` wird die Reihenfolge der von der Datenbank zurückgelieferten
Werte beeinflusst.
Nehmen wir an, wir haben eine Studenten-Tabelle wie folgt:

| Spaltenname | Typ     |
|:------------|:--------|
| mat_num     | Integer |
| first_name  | String  |
| last_name   | String  |

Wollten wir uns jetzt alle Studenten nach ihren Nachnamen geordnet ausgeben lassen,
könnten wir das über folgende Anfrage tun:

```sql
SELECT *
FROM studenten
ORDER BY studenten.last_name ASC;
```

Das `ASC` steht hier für "Ascending", also aufsteigend.
Wir könnten auch `DESC` schreiben, dann würden die Ergebnisse absteigend sortiert,
also der größte Wert als erstes.
Wenn man gar nichts schreibt, nimmt die Datenbank immer `ASC` an.

Wollten wir zusätzlich noch nach dem Vornamen sortieren (wie das z.B. im
  Adressbuch gemacht wird), könnten wir noch eine zweite Spalte angeben:

```sql
SELECT *
FROM studenten
ORDER BY studenten.last_name ASC, studenten.first_name ASC;
```

Hier werden dann (ähnlich der einen Übungsaufgabe) die Studenten zuerst nach
ihrem Nachnamen und - wenn diese gleich sind - dann nach ihren Vornamen sortiert.

## Kleinigkeiten bzgl. des Connectors

Wenn der Connector einen Fehler ausgibt, so enthält dieser meist folgende Teile:

- **Gelb**: Die Anfrage, die den Fehler verursacht hat
- **Rot**: Der Fehler, den die Datenbank zurückgegeben hat

Darunter steht dann immer noch einiges in weiß. Das sind die Aufrufe
aus dem Ruby-Programm und können größtenteils ignoriert werden.

Wenn ihr herausfinden wollt, in welcher Zeile eures Programms der Fehler
entstanden ist, könnt ihr diese weißen Zeilen von oben nach unten durchgehen
und dann die erste Zeile nehmen, in der eure Dateiname (und nicht sqlite_connector
oder sowas) steht. Dahinter steht eine Zahl, die der Zeilennummer entspricht.
