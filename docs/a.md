# qezun

qezun grew out of a script I kept copying between projects to handle line guard in text strings.

qezun: compact text utility for line guard (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because grapheme clusters, not code points, are what users see as characters. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qezun input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.
- Case folding is not the same as lowercasing for some scripts.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts.

## Example report

```
qezun: string 1: warn - grapheme clusters, not code points, are what users see as ch
qezun: string 2: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
qezun: string 3: ok - whitespace includes more than space and tab in Unicode
qezun: string 4: fix - the longest common subsequence is quadratic in time without 
qezun: string 5: ok - a similarity ratio needs a stated denominator to be comparab
qezun: string 6: fix - case folding is not the same as lowercasing for some scripts
qezun: string 7: warn - grapheme clusters, not code points, are what users see as ch
qezun: string 8: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
qezun: string 9: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
