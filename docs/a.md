# xipum

xipum checks SQL statements for idx diff problems and prints a short, stable report you can diff in CI.

xipum: compact sql utility for idx diff (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: string literals may contain semicolons, and comments can hide parts of a statement from naive splitters.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xipum input.sql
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
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- NULL comparisons need IS NULL, not =.
- Keywords are case-insensitive but identifiers may not be.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
xipum: statement 1: ok - string literals may contain semicolons
xipum: statement 2: fix - comments can hide parts of a statement from naive splitters
xipum: statement 3: fix - a trailing semicolon is optional in some clients and require
xipum: statement 4: fix - NULL comparisons need IS NULL, not =
xipum: statement 5: warn - keywords are case-insensitive but identifiers may not be
xipum: statement 6: ok - identifier quoting differs between dialects (double quotes, 
xipum: statement 7: fix - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
