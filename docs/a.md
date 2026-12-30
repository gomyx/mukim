# hoqem

hoqem validates INI and config files for sec count and reports problems in a stable, sortable format.

Sec count checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m hoqem sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Line continuation with leading whitespace is a Python configparser feature. That alone justifies a check. Add the fact that keys outside any section are accepted by some parsers and rejected by others.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Inline comments after a value are part of the value for some parsers.
- Section names may or may not be case-sensitive.
- There is no INI standard; every parser picks its own comment and escape rules.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads settings incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules. Repeated keys either override, append or raise, depending on the library.

## Example run

```
[FIXABLE] hoqem setting=1 line continuation with leading whitespace is a Python config
[FIXABLE] hoqem setting=2 keys outside any section are accepted by some parsers and re
[OK] hoqem setting=3 inline comments after a value are part of the value for some
[OK] hoqem setting=4 section names may or may not be case-sensitive
[WARN] hoqem setting=5 there is no INI standard; every parser picks its own comment
[FIXABLE] hoqem setting=6 repeated keys either override, append or raise, depending on
[OK] hoqem setting=7 line continuation with leading whitespace is a Python config
[FIXABLE] hoqem setting=8 keys outside any section are accepted by some parsers and re
[OK] hoqem setting=9 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
