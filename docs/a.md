# duzif

I wrote duzif after the third time flow score in YAML documents broke a release; it is one TypeScript file.

duzif - flow score for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m duzif sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
duzif [repair] document #1: anchors and aliases can expand exponentially (the billion la
duzif [pass] document #2: tabs are not allowed for indentation, only spaces
duzif [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
duzif [pass] document #4: a document can hold several streams separated by ---
duzif [note] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
duzif [note] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
duzif [repair] document #7: anchors and aliases can expand exponentially (the billion la
duzif [note] document #8: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

duzif only handles fragment guard for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
