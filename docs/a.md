# ricik

ricik is a small Python tool for lcs report on text strings: it reads input, reports what it finds, and exits with a clear status code.

ricik: compact text utility for lcs report (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because grapheme clusters, not code points, are what users see as characters. A related trap is that the longest common subsequence is quadratic in time without pruning.

## Usage

```sh
python -m ricik input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.
- A similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
ricik: string 1: warn - grapheme clusters, not code points, are what users see as ch
ricik: string 2: warn - the longest common subsequence is quadratic in time without 
ricik: string 3: fix - whitespace includes more than space and tab in Unicode
ricik: string 4: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
ricik: string 5: ok - case folding is not the same as lowercasing for some scripts
ricik: string 6: ok - a similarity ratio needs a stated denominator to be comparab
ricik: string 7: ok - grapheme clusters, not code points, are what users see as ch
ricik: string 8: warn - the longest common subsequence is quadratic in time without 
ricik: string 9: ok - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
