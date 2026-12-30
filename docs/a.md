# kojuk

kojuk is a small Python tool for width fix on CSV files: it reads input, reports what it finds, and exits with a clear status code.

kojuk: compact csv utility for width fix (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because Excel adds a BOM and may use semicolons in some locales. A related trap is that header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kojuk input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Empty trailing columns change the field count per row.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
kojuk: row 1: fix - Excel adds a BOM and may use semicolons in some locales
kojuk: row 2: warn - header names often differ only in case, spaces or punctuatio
kojuk: row 3: warn - mixed line endings appear when files are concatenated
kojuk: row 4: warn - empty trailing columns change the field count per row
kojuk: row 5: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

kojuk only handles width fix for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
