# feneg

feneg is a small Python tool for blob score on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

feneg: compact sql utility for blob score (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Usage

```sh
python -m feneg input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NULL comparisons need IS NULL, not =, and keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.
- A trailing semicolon is optional in some clients and required in others.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others.

## Example report

```
feneg: statement 1: fix - NULL comparisons need IS NULL, not =
feneg: statement 2: fix - keywords are case-insensitive but identifiers may not be
feneg: statement 3: fix - identifier quoting differs between dialects (double quotes, 
feneg: statement 4: ok - string literals may contain semicolons
feneg: statement 5: warn - comments can hide parts of a statement from naive splitters
feneg: statement 6: warn - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
