# raqit

raqit checks text strings for ngram report problems and prints a short, stable report you can diff in CI.

raqit: compact text utility for ngram report (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because grapheme clusters, not code points, are what users see as characters. A related trap is that case folding is not the same as lowercasing for some scripts.

## Usage

```sh
python -m raqit input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.
- Whitespace includes more than space and tab in Unicode.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
raqit: string 1: fix - grapheme clusters, not code points, are what users see as ch
raqit: string 2: fix - case folding is not the same as lowercasing for some scripts
raqit: string 3: warn - the longest common subsequence is quadratic in time without 
raqit: string 4: fix - a similarity ratio needs a stated denominator to be comparab
raqit: string 5: ok - whitespace includes more than space and tab in Unicode
raqit: string 6: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
raqit: string 7: fix - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

raqit only handles ngram report for text strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
