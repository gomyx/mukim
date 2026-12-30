# gepir

gepir grew out of a script I kept copying between projects to handle bidi trace in text strings.

gepir: compact text utility for bidi trace (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Usage

```sh
python -m gepir input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because whitespace includes more than space and tab in Unicode. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
gepir: string 1: ok - whitespace includes more than space and tab in Unicode
gepir: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
gepir: string 3: ok - a similarity ratio needs a stated denominator to be comparab
gepir: string 4: fix - case folding is not the same as lowercasing for some scripts
gepir: string 5: ok - the longest common subsequence is quadratic in time without 
gepir: string 6: warn - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
