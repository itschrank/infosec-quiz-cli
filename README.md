# Karteikarten – Information Security Strategy

Kleines Kommandozeilen-Quiz zur Klausurvorbereitung für den Kurs *Information Security Strategy*. Die Fragen erscheinen wie Karteikarten im Multiple-Choice-Format, bei jedem Start in anderer Reihenfolge.

## Features

- 125 Fragen zu Grundbegriffen, Schutzzielen, OSI-Modell, Notfallmanagement, Risikomanagement, Schwachstellen, Schadsoftware, Kryptographie, Audits, Datenschutz u. v. m.
- Beim Start wählst du, wie viele Fragen du üben willst (1 bis 100)
- Fragen und Antwortoptionen werden bei jedem Start neu gemischt
- Antworten per Buchstabe (`a`, `b`, `c`, …)
- Nach jeder Antwort: RICHTIG oder FALSCH, die richtige Antwort und ein kurzer Merksatz
- Am Ende: Punktestand und Liste der falsch beantworteten Fragen

## Voraussetzungen

- Python 3.8 oder neuer
- Keine zusätzlichen Pakete

## Benutzung

```bash
python3 karteikarten.py
```

Das Programm fragt dann nach der Anzahl der Fragen.

Die Anzahl kann auch direkt übergeben werden:

```bash
python3 karteikarten.py 20
```

Mit `q` beendest du das Quiz vorzeitig.

## Beispiel

```
Frage 1/5: Welche Metadaten sieht ein Mitleser auf Schicht 3?
  a) IP-Adressen
  b) den Mailtext
  c) Passwörter
  d) MAC-Adressen
Deine Antwort: a
  -> RICHTIG!
  Richtige Antwort: a) IP-Adressen
  Merke: Auf Schicht 2 sind es MAC-Adressen.
```

## Eigene Fragen hinzufügen

Die Fragen stehen in der Liste `FRAGEN` am Anfang von `karteikarten.py`. Jeder Eintrag ist ein Tupel:

```python
("Frage", "richtige Antwort", ["falsch 1", "falsch 2", "falsch 3"], "Erklärung / Merksatz"),
```

Pro Frage sollten mindestens drei falsche Antworten angegeben werden. Die Reihenfolge der Optionen wird automatisch gemischt.

## Hinweise

- Die Fragen sind Lernhilfen und wurden aus eigenen Vorlesungsnotizen und einer Zusammenfassung erstellt. Sie können Fehler enthalten und ersetzen nicht das Lesen der Kursunterlagen.
- Die Fragen enthalten keine Inhalte aus dem Originalskript im Wortlaut. Das Skript des Kurses ist urheberrechtlich geschützt (nur zum persönlichen Gebrauch) und gehört nicht ins Repository.

## Lizenz

Dieses Projekt steht unter der MIT-Lizenz. Du darfst den Code frei nutzen, kopieren, ändern und weitergeben, solange der Lizenzhinweis erhalten bleibt. Die Software wird ohne Gewährleistung bereitgestellt.
