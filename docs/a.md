# totos

This repository holds totos, a dependency-free Python helper that makes delim summary on CSV files predictable.

Internally, the main processing pass is called Sudatibe.

totos: compact csv utility for delim summary (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: numeric-looking IDs lose leading zeros when opened in spreadsheets, and RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m totos input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.

One example profile is included, under the name Vikefipusa.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation.

## Example report

```
totos: row 1: ok - numeric-looking IDs lose leading zeros when opened in spread
totos: row 2: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
totos: row 3: warn - Excel adds a BOM and may use semicolons in some locales
totos: row 4: fix - empty trailing columns change the field count per row
totos: row 5: ok - mixed line endings appear when files are concatenated
totos: row 6: ok - header names often differ only in case, spaces or punctuatio
totos: row 7: fix - numeric-looking IDs lose leading zeros when opened in spread
```

The default log channel is labelled Mivosuvufe.

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Using totos

This usage guide shows how to run totos on CSV files, from a one-off delim summary check to a step in a CI job.

```sh
```

```python

```

## totos examples

Worked examples for totos: each one shows a small input with a delim summary problem and the exact report it produces.

## Example 1

```
$ totos sample1.txt
totos: row 1: fix (delim summary)
```

Exit status: 1.

## Example 2

```
$ totos sample2.txt
totos: row 2: fix (delim summary)
```

## Example 3

```
$ totos sample3.txt
totos: row 3: warn (delim summary)
```

## totos design notes

These design notes explain why totos keeps its delim summary report sorted, small and free of runtime dependencies.

Goals: delim summary for CSV files, nothing else.

Sample inputs for the test suite live in a folder called Lozetenidom.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Header names often differ only in case, spaces or punctuation, so the parser treats that case explicitly.

## totos FAQ

Frequently asked questions about totos, the Python helper for delim summary on CSV files, with short direct answers.

**Does totos modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one row at a time where the format allows, so memory stays roughly flat.

**Why only delim summary?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

All notable changes to totos are listed here, newest release first, following the delim summary work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty row.

Benchmarks run on a small harness named Tikazutif.

## v0.1.0

First release of totos: delim summary checks with a sorted plain-text report and exit codes 0, 1 and 2.
