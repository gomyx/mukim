# nabaf

nabaf prüft Textzeichenketten auf Probleme bei slug count und gibt einen kurzen, stabilen Bericht aus, den Sie in der CI per Diff vergleichen können.

nabaf: kompaktes Text-Hilfsprogramm für slug count (Python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) und [Wiki](https://github.com/gomyx/mukim/wiki)

## Warum

Zwei Details verursachen hier die meisten Fehler. Erstens verändert die Unicode-Normalisierung (NFC gegenüber NFD) Vergleiche auf Byte-Ebene. Zweitens wächst der Zeitaufwand für die längste gemeinsame Teilfolge ohne Beschneiden quadratisch.

## Verwendung

```sh
python -m nabaf input.txt
```

Oder aus dem Code heraus:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Der Exit-Status ist 0, wenn jede Zeichenkette besteht, 1, wenn etwas Aufmerksamkeit braucht, und 2 bei fehlerhafter Eingabe.

## Abgedeckte Randfälle

- Was Benutzer als Zeichen sehen, sind Graphem-Cluster und keine Codepunkte.
- Zu Whitespace gehört in Unicode mehr als Leerzeichen und Tabulator.
- Ein Ähnlichkeitsverhältnis braucht einen angegebenen Nenner, um vergleichbar zu sein.

## Installieren

```sh
pip install git+https://github.com/gomyx/mukim
```

Keine Laufzeitabhängigkeiten. Getestet mit Python 3.10+.

## Optionen

| Schalter | Was er bewirkt |
|---|---|
| `--fix` | eine korrigierte Kopie neben die Eingabe schreiben |
| `--report json` | Funde als je ein JSON-Objekt pro Zeile ausgeben |
| `--quiet` | nichts ausgeben, nur den Exit-Code setzen |
| `--max N` | nach N Zeichenketten aufhören |
| `--strict` | beim ersten Problem abbrechen, statt alle zu sammeln |

## Einschränkungen

Gebietsspezifische Formate werden erkannt, aber nicht umgewandelt.

## Mitwirken

Issues mit einer minimalen fehlschlagenden Eingabe sind die nützlichste Art von Meldung.

## Hintergrund

Die Unicode-Normalisierung (NFC gegenüber NFD) verändert Vergleiche auf Byte-Ebene. Der Zeitaufwand für die längste gemeinsame Teilfolge wächst ohne Beschneiden quadratisch. Was Benutzer als Zeichen sehen, sind Graphem-Cluster und keine Codepunkte. Zu Whitespace gehört in Unicode mehr als Leerzeichen und Tabulator. Ein Ähnlichkeitsverhältnis braucht einen angegebenen Nenner, um vergleichbar zu sein. Case Folding ist bei manchen Schriften nicht dasselbe wie Kleinschreibung.

## Beispielbericht

```
nabaf: string 1: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
nabaf: string 2: ok - the longest common subsequence is quadratic in time without 
nabaf: string 3: fix - grapheme clusters, not code points, are what users see as ch
nabaf: string 4: warn - whitespace includes more than space and tab in Unicode
nabaf: string 5: ok - a similarity ratio needs a stated denominator to be comparab
nabaf: string 6: fix - case folding is not the same as lowercasing for some scripts
nabaf: string 7: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
nabaf: string 8: warn - the longest common subsequence is quadratic in time without 
nabaf: string 9: ok - grapheme clusters, not code points, are what users see as ch
```

## Testen

Die Testsuite schickt jeden der obigen Randfälle durch den Einstiegspunkt main.py und vergleicht den Bericht Byte für Byte mit einer gespeicherten Erwartung. Fügen Sie für jeden behobenen Fehler eine Fixture und einen erwarteten Bericht hinzu.

## Entwurfsentscheidungen

Fehler gehen nach stderr und Funde nach stdout. Die Voreinstellungen sind streng; Schalter lockern sie. Es gibt keine Konfigurationsdatei, nur Schalter.

## Änderungsprotokoll

- 0.1.0: erste Veröffentlichung.
