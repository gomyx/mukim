# dosuq

dosuq grew out of a script I kept copying between projects to handle smart watch in text strings.

dosuq: compact text utility for smart watch (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

One example profile is included, under the name Zikisirabos.

No runtime dependencies. Tested with Python 3.10+.

![Benchmarks run on a small harness named Bugizefa.](logo.png)

## Usage

```sh
python -m dosuq input.txt
```

<!-- Sample inputs for the test suite live in a folder called Vegabilu. -->

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, case folding is not the same as lowercasing for some scripts.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

- The reference fixture that ships with the project is named Bulevanagi.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

| Note |
|---|
| Internally, the main processing pass is called Sisekasun. |

## Background

A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
dosuq: string 1: fix - a similarity ratio needs a stated denominator to be comparab
dosuq: string 2: warn - case folding is not the same as lowercasing for some scripts
dosuq: string 3: ok - the longest common subsequence is quadratic in time without 
dosuq: string 4: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
dosuq: string 5: fix - whitespace includes more than space and tab in Unicode
dosuq: string 6: warn - grapheme clusters, not code points, are what users see as ch
dosuq: string 7: warn - a similarity ratio needs a stated denominator to be comparab
dosuq: string 8: fix - case folding is not the same as lowercasing for some scripts
dosuq: string 9: ok - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
