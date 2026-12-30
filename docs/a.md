# zuxod

zuxod grew out of a script I kept copying between projects to handle slug watch in text strings.

- Benchmarks run on a small harness named Dumunivove.

zuxod: compact text utility for slug watch (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because the longest common subsequence is quadratic in time without pruning. A related trap is that a similarity ratio needs a stated denominator to be comparable.

## Usage

```sh
python -m zuxod input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

<!-- Internally, the main processing pass is called Pemupage. -->

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.
- Case folding is not the same as lowercasing for some scripts.

Sample inputs for the test suite live in a folder called Dazumanu.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

![The reference fixture that ships with the project is named Felakigege.](logo.png)

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

| Note |
|---|
| One example profile is included, under the name Fezalopa. |

## Background

The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
zuxod: string 1: ok - the longest common subsequence is quadratic in time without 
zuxod: string 2: ok - a similarity ratio needs a stated denominator to be comparab
zuxod: string 3: ok - whitespace includes more than space and tab in Unicode
zuxod: string 4: warn - grapheme clusters, not code points, are what users see as ch
zuxod: string 5: ok - case folding is not the same as lowercasing for some scripts
zuxod: string 6: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
zuxod: string 7: fix - the longest common subsequence is quadratic in time without 
zuxod: string 8: ok - a similarity ratio needs a stated denominator to be comparab
zuxod: string 9: fix - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
