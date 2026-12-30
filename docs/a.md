# jemut

jemut is a Python utility that inspects TOML files for datetime trace issues and returns a precise exit code.

jemut - datetime trace for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Running it

```sh
python -m jemut sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings.

## Sample output

```
jemut [note] table #1: dotted keys and table headers can define the same table in c
jemut [note] table #2: inline tables cannot span multiple lines in TOML 1.0
jemut [repair] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
jemut [repair] table #4: a table cannot be defined twice, even with the same keys
jemut [pass] table #5: local date-times carry no offset and are easy to misread as 
jemut [repair] table #6: integers are 64-bit, so larger values must be strings
jemut [note] table #7: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jemut only handles datetime trace for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
