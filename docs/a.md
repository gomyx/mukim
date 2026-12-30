# moqab

This repository holds moqab, a dependency-free Python helper that makes delim trace on CSV files predictable.

moqab: compact csv utility for delim trace (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Two details cause most bugs here. First, RFC 4180 is followed loosely; quoted newlines inside fields are common. Second, Excel adds a BOM and may use semicolons in some locales.

## Usage

```sh
python -m moqab input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Empty trailing columns change the field count per row.
- Header names often differ only in case, spaces or punctuation.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
moqab: row 1: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
moqab: row 2: ok - Excel adds a BOM and may use semicolons in some locales
moqab: row 3: fix - mixed line endings appear when files are concatenated
moqab: row 4: fix - empty trailing columns change the field count per row
moqab: row 5: fix - header names often differ only in case, spaces or punctuatio
moqab: row 6: fix - numeric-looking IDs lose leading zeros when opened in spread
moqab: row 7: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
moqab: row 8: ok - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
