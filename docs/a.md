# pekof

Nutzen Sie pekof, wenn c14n score bei XML-Dokumenten in der CI laut fehlschlagen soll statt leise in der Produktion.

C14n score-Prüfungen für XML-Dokumente (TypeScript, eine einzelne Datei, keine Abhängigkeiten)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) und [Wiki](https://github.com/gomyx/mukim/wiki)

## Das Problem

Die Reihenfolge der Attribute ist bedeutungslos, deshalb muss für die kanonische Form sortiert werden. Allein das rechtfertigt schon eine Prüfung. Dazu kommt, dass Namensraum-Präfixe beliebig sind; nur die URI identifiziert den Namensraum.

## Schnellstart

```sh
npx pekof sample.xml
```

Aus dem Code heraus:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Gibt 0 zurück, wenn nichts gefunden wurde, 1, wenn eine Prüfung fehlgeschlagen ist, und 2, wenn die Eingabe nicht gelesen werden konnte.

## Prüfungen

- Leerraum zwischen Elementen kann bedeutsam sein oder auch nicht.
- Externe Entitäten können lokale Dateien lesen, wenn der Parser sie auflöst (XXE).
- CDATA-Abschnitte und maskierter Text sind nach dem Parsen gleichwertig.

## Einrichtung

```sh
npm install github:gomyx/mukim
```

Keine Abhängigkeiten; erfordert Node 20 oder neuer.

## Kommandozeilenoptionen

| Option | Wirkung |
|---|---|
| `--apply` | Korrekturen in eine neue Datei schreiben |
| `--first N` | nur die ersten N Elemente prüfen |
| `--stop` | nach der ersten fehlgeschlagenen Prüfung anhalten |
| `--no-output` | nur der Exit-Status zählt |

## Nicht unterstützt

Krankhafte Eingaben können langsam sein; Korrektheit geht vor.

## Probleme melden

Pull Requests sollten einen Test hinzufügen, der vor der Korrektur fehlschlägt.

## Referenz

Die Reihenfolge der Attribute ist bedeutungslos, deshalb muss für die kanonische Form sortiert werden. Namensraum-Präfixe sind beliebig; nur die URI identifiziert den Namensraum. Leerraum zwischen Elementen kann bedeutsam sein oder auch nicht. Externe Entitäten können lokale Dateien lesen, wenn der Parser sie auflöst (XXE). CDATA-Abschnitte und maskierter Text sind nach dem Parsen gleichwertig. Die in der XML-Deklaration angegebene Kodierung muss zu den tatsächlichen Bytes passen.

## Beispiellauf

```
[FIXABLE] pekof element=1 attribute order is not significant, so canonical form needs 
[OK] pekof element=2 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] pekof element=3 whitespace between elements may or may not be significant
[OK] pekof element=4 external entities can read local files if the parser resolve
[FIXABLE] pekof element=5 CDATA sections and escaped text are equivalent after parsing
```

## So wird getestet

Die Tests lassen jede Prüfung auf kleinen Eingaben laufen und vergleichen das Ergebnis mit einer Golden-Datei. Für jede Regression kommt eine neue Golden-Datei hinzu.

## Grundsätze

Ergebnisse gehen nach stdout, Fehler nach stderr. Unklare Eingaben werden markiert statt interpretiert. Stabile Reihenfolge der Ergebnisse.

## Veröffentlichungen

- 0.1.0 wurde als GitHub-Release veröffentlicht.

## Umfang

pekof kümmert sich ausschließlich um c14n score für XML-Dokumente. Alles darüber hinaus, etwa Formate umzuwandeln oder andere Probleme zu beheben, bleibt anderen Werkzeugen überlassen, damit die Ausgabe klein und vorhersehbar bleibt.

## Status

Das Projekt ist jung, wird aber täglich genutzt. Jede Version steht mit Hinweisen auf der Release-Seite, und die Changelog-Datei spiegelt diese Hinweise wider.
