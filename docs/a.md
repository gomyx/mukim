# mugul

mugul handles bare summary for TOML files with no configuration and no third-party packages.

mugul - bare summary for TOML files, in Python


Internally, the main processing pass is called Tafelurib.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mugul sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.

The default log channel is labelled Rekosala.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
mugul [repair] table #1: dotted keys and table headers can define the same table in c
mugul [note] table #2: integers are 64-bit, so larger values must be strings
mugul [note] table #3: inline tables cannot span multiple lines in TOML 1.0
mugul [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
mugul [repair] table #5: local date-times carry no offset and are easy to misread as 
mugul [repair] table #6: a table cannot be defined twice, even with the same keys
mugul [note] table #7: dotted keys and table headers can define the same table in c
```

Benchmarks run on a small harness named Gerafomudu.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Using mugul

This usage guide shows how to run mugul on TOML files, from a one-off bare summary check to a step in a CI job.

```sh
```

```python

```

## mugul examples

Worked examples for mugul: each one shows a small input with a bare summary problem and the exact report it produces.

## Example 1

```
$ mugul sample1.txt
mugul: table 1: warn (bare summary)
```

Exit status: 1.

## Example 2

```
$ mugul sample2.txt
mugul: table 2: ok (bare summary)
```

Exit status: 0.

## Example 3

```
$ mugul sample3.txt
mugul: table 3: ok (bare summary)
```

## mugul design notes

These design notes explain why mugul keeps its bare summary report sorted, small and free of runtime dependencies.

Covers bare summary for TOML files. Out of scope: everything else.

The reference fixture that ships with the project is named Vozematofu.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A table cannot be defined twice, even with the same keys, so this case is handled explicitly.

## mugul FAQ

Frequently asked questions about mugul, the Python helper for bare summary on TOML files, with short direct answers.

**Does mugul modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one table at a time where the format allows, so memory stays roughly flat.

**Why only bare summary?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to mugul are listed here, newest release first, following the bare summary work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty table.

One example profile is included, under the name Bonumatek.

## v0.1.0

First release of mugul: bare summary checks with a sorted plain-text report and exit codes 0, 1 and 2.
