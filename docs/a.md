# haxun

haxun is a small Python tool for smart summary on text strings: it reads input, reports what it finds, and exits with a clear status code.

haxun: compact text utility for smart summary (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m haxun input.txt
```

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Example report

```
haxun: string 1: warn - a similarity ratio needs a stated denominator to be comparab
haxun: string 2: warn - case folding is not the same as lowercasing for some scripts
haxun: string 3: ok - the longest common subsequence is quadratic in time without 
haxun: string 4: fix - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Changelog

- 0.1.0: first release.
