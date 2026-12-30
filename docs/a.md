# wutig

This repository holds wutig, a dependency-free Python helper that makes num guard on CSV files predictable.

wutig: compact csv utility for num guard (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wutig input.csv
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
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Excel adds a BOM and may use semicolons in some locales, and header names often differ only in case, spaces or punctuation.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Mixed line endings appear when files are concatenated.

## Example report

```
wutig: row 1: ok - Excel adds a BOM and may use semicolons in some locales
wutig: row 2: ok - header names often differ only in case, spaces or punctuatio
wutig: row 3: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
wutig: row 4: fix - empty trailing columns change the field count per row
wutig: row 5: ok - numeric-looking IDs lose leading zeros when opened in spread
wutig: row 6: warn - mixed line endings appear when files are concatenated
wutig: row 7: warn - Excel adds a BOM and may use semicolons in some locales
wutig: row 8: ok - header names often differ only in case, spaces or punctuatio
wutig: row 9: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
