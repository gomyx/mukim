# xikil

xikil is a small Python tool for bidi fix on text strings: it reads input, reports what it finds, and exits with a clear status code.

xikil: compact text utility for bidi fix (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Two details cause most bugs here. First, the longest common subsequence is quadratic in time without pruning. Second, a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xikil input.txt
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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
xikil: string 1: warn - the longest common subsequence is quadratic in time without 
xikil: string 2: ok - a similarity ratio needs a stated denominator to be comparab
xikil: string 3: warn - grapheme clusters, not code points, are what users see as ch
xikil: string 4: warn - whitespace includes more than space and tab in Unicode
xikil: string 5: warn - case folding is not the same as lowercasing for some scripts
xikil: string 6: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
xikil: string 7: warn - the longest common subsequence is quadratic in time without 
xikil: string 8: warn - a similarity ratio needs a stated denominator to be comparab
xikil: string 9: fix - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
