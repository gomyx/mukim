# xolet

xolet exists because interp guard on INI and config files kept going wrong in our scripts.

Interp guard checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: section names may or may not be case-sensitive. Example two: inline comments after a value are part of the value for some parsers.

## Quick start

```sh
python -m xolet sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Keys outside any section are accepted by some parsers and rejected by others.
- Line continuation with leading whitespace is a Python configparser feature.
- Repeated keys either override, append or raise, depending on the library.
- There is no INI standard; every parser picks its own comment and escape rules.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N settings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. Keys outside any section are accepted by some parsers and rejected by others. Line continuation with leading whitespace is a Python configparser feature. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[WARN] xolet setting=1 section names may or may not be case-sensitive
[OK] xolet setting=2 inline comments after a value are part of the value for some
[WARN] xolet setting=3 keys outside any section are accepted by some parsers and re
[OK] xolet setting=4 line continuation with leading whitespace is a Python config
[WARN] xolet setting=5 repeated keys either override, append or raise, depending on
[FIXABLE] xolet setting=6 there is no INI standard; every parser picks its own comment
[FIXABLE] xolet setting=7 section names may or may not be case-sensitive
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
