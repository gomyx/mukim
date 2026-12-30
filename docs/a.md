# gofew

gofew: point it at your TOML files, get a list of multiline scan findings, nothing more.

gofew - multiline scan for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m gofew sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
gofew [note] table #1: inline tables cannot span multiple lines in TOML 1.0
gofew [repair] table #2: integers are 64-bit, so larger values must be strings
gofew [note] table #3: dotted keys and table headers can define the same table in c
gofew [pass] table #4: a table cannot be defined twice, even with the same keys
gofew [repair] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

gofew only handles multiline scan for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest table that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
