# tadow

tadow ist ein Python-Werkzeug, das Farbwerte auf Probleme bei nearest audit untersucht und einen genauen Exit-Code zurückgibt.

tadow - nearest audit für Farbwerte, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) und [Wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Zum Hintergrund: Der WCAG-Kontrast verwendet die relative Leuchtdichte und nicht die wahrgenommene Helligkeit. Dazu kommt, dass benannte CSS-Farben leicht von gleich geschriebenen X11-Namen abweichen.

## Ausführen

```sh
python -m tadow sample.color
```

Aus dem Code heraus:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit-Codes: 0 sauber, 1 Befunde, 2 Eingabe nicht lesbar.

## Was erkannt wird

- Alpha kann als 0-1 oder als Prozentwert geschrieben werden.
- Hex-Farben gibt es in Formen mit 3, 4, 6 und 8 Stellen.
- SRGB-Werte sind gammakodiert, deshalb wird das Ergebnis beim Mitteln dunkler.

## Installation

```sh
pip install git+https://github.com/gomyx/mukim
```

Eine einzelne Datei, nur die Standardbibliothek. Läuft mit Python 3.10 oder neuer.

## Schalter

| Option | Wirkung |
|---|---|
| `--fail-fast` | beim ersten Befund anhalten |
| `--silent` | Ausgabe unterdrücken; nur der Exit-Code zählt |
| `--format ndjson` | ein JSON-Objekt pro Befund |

## Bekannte Lücken

Fehlerhafte Farben werden markiert, aber nicht repariert.

## Mithelfen

Patches mit einer Fixture lassen sich leicht übernehmen.

## Hinweise zu Farbwerten

Der WCAG-Kontrast verwendet die relative Leuchtdichte und nicht die wahrgenommene Helligkeit. Benannte CSS-Farben weichen leicht von gleich geschriebenen X11-Namen ab. Alpha kann als 0-1 oder als Prozentwert geschrieben werden. Hex-Farben gibt es in Formen mit 3, 4, 6 und 8 Stellen. SRGB-Werte sind gammakodiert, deshalb wird das Ergebnis beim Mitteln dunkler. Die Helligkeit in HSL ist wahrnehmungsmäßig nicht gleichabständig; OKLCH kommt dem näher.

## Beispielausgabe

```
tadow [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
tadow [pass] color #2: named CSS colors differ slightly from X11 names with the sam
tadow [note] color #3: alpha may be written as 0-1 or as a percentage
tadow [pass] color #4: hex colors come in 3, 4, 6 and 8 digit forms
tadow [note] color #5: sRGB values are gamma-encoded, so averaging them darkens the
tadow [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Jede Regel hat eine Fixture unter tests/ und einen erwarteten Bericht; der Runner vergleicht beide exakt. Ein behobener Fehler bekommt eine neue Fixture.

## Getroffene Entscheidungen

Befunde gehen nach stdout, Diagnosen nach stderr. Standardmäßig streng, mit Schaltern zum Lockern. Die Ausgabe ist geordnet und reproduzierbar.

## Verlauf

- v0.1.0: erste getaggte Veröffentlichung.

## Umfang

tadow kümmert sich ausschließlich um nearest audit für Farbwerte. Alles darüber hinaus, etwa Formate umzuwandeln oder andere Probleme zu beheben, bleibt anderen Werkzeugen überlassen, damit die Ausgabe klein und vorhersehbar bleibt.

## Status

Das Projekt ist jung, wird aber täglich genutzt. Jede Version steht mit Hinweisen auf der Release-Seite, und die Changelog-Datei spiegelt diese Hinweise wider.

## Unterstützung

Eröffnen Sie ein Issue mit der kleinsten Farbe, an der sich das Problem zeigt, dem genauen Befehl, den Sie ausgeführt haben, und der erwarteten Ausgabe. Meldungen mit einer fehlschlagenden Eingabe werden zuerst behoben.
