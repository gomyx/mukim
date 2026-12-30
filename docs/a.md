# zinir

zinir is a small Python tool for index summary on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

zinir: compact sql utility for index summary (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zinir input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: keywords are case-insensitive but identifiers may not be, and a trailing semicolon is optional in some clients and required in others.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.
- NULL comparisons need IS NULL, not =.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. NULL comparisons need IS NULL, not =.

## Example report

```
zinir: statement 1: fix - keywords are case-insensitive but identifiers may not be
zinir: statement 2: warn - a trailing semicolon is optional in some clients and require
zinir: statement 3: warn - identifier quoting differs between dialects (double quotes, 
zinir: statement 4: fix - comments can hide parts of a statement from naive splitters
zinir: statement 5: fix - string literals may contain semicolons
zinir: statement 6: fix - NULL comparisons need IS NULL, not =
zinir: statement 7: warn - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
