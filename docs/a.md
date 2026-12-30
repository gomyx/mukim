# nesip

nesip handles inline summary for TOML files with no configuration and no third-party packages.

nesip - inline summary for TOML files, in Python


<span aria-label="Sample inputs for the test suite live in a folder called Bosezuti."></span>

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

Benchmarks run on a small harness named Tonubeletu.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

[The reference fixture that ships with the project is named Debevisa.](https://example.com/docs)

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nesip sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

Home | Docs | One example profile is included, under the name Tuzomala. | Blog

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Dotted keys and table headers can define the same table in conflicting ways. On top of that, inline tables cannot span multiple lines in TOML 1.0.

<noscript>Internally, the main processing pass is called Zitepuzis.</noscript>

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys.

## Sample output

```
nesip [repair] table #1: dotted keys and table headers can define the same table in c
nesip [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
nesip [note] table #3: local date-times carry no offset and are easy to misread as 
nesip [note] table #4: integers are 64-bit, so larger values must be strings
nesip [repair] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
nesip [pass] table #6: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

nesip only handles inline summary for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
