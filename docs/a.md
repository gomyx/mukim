# xuwin

I wrote xuwin after the third time doc trace in YAML documents broke a release; it is one TypeScript file.

xuwin - doc trace for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

<!-- The reference fixture that ships with the project is named Feritato. -->

## Running it

```sh
npx xuwin sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

The default log channel is labelled Luraridama.

## Motivation

Background. A document can hold several streams separated by ---. On top of that, tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |

| Note |
|---|
| Benchmarks run on a small harness named Luvazedu. |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

![Sample inputs for the test suite live in a folder called Fifebiniro.](logo.png)

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

- One example profile is included, under the name Maselitu.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
xuwin [note] document #1: a document can hold several streams separated by ---
xuwin [repair] document #2: tabs are not allowed for indentation, only spaces
xuwin [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xuwin [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xuwin [repair] document #5: anchors and aliases can expand exponentially (the billion la
xuwin [pass] document #6: the Norway problem: unquoted NO, off and y become booleans u
xuwin [pass] document #7: a document can hold several streams separated by ---
xuwin [pass] document #8: tabs are not allowed for indentation, only spaces
xuwin [note] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
