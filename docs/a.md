# boxiw

boxiw grew out of a script I kept copying between projects to handle indent fix in text strings.

boxiw: compact text utility for indent fix (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because Unicode normalization (NFC vs NFD) changes byte-level comparisons. A related trap is that a similarity ratio needs a stated denominator to be comparable.

## Usage

```sh
python -m boxiw input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- Grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode.

## Example report

```
boxiw: string 1: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
boxiw: string 2: warn - a similarity ratio needs a stated denominator to be comparab
boxiw: string 3: ok - case folding is not the same as lowercasing for some scripts
boxiw: string 4: warn - the longest common subsequence is quadratic in time without 
boxiw: string 5: ok - grapheme clusters, not code points, are what users see as ch
boxiw: string 6: ok - whitespace includes more than space and tab in Unicode
boxiw: string 7: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

boxiw only handles indent fix for text strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
