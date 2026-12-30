# tuqif

tuqif exists because continuation sort on INI and config files kept going wrong in our scripts.

Continuation sort checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: repeated keys either override, append or raise, depending on the library. Example two: keys outside any section are accepted by some parsers and rejected by others.

## Quick start

```sh
python -m tuqif sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Inline comments after a value are part of the value for some parsers.
- Line continuation with leading whitespace is a Python configparser feature.
- There is no INI standard; every parser picks its own comment and escape rules.
- Section names may or may not be case-sensitive.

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
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Repeated keys either override, append or raise, depending on the library. Keys outside any section are accepted by some parsers and rejected by others. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive.

## Example run

```
[FIXABLE] tuqif setting=1 repeated keys either override, append or raise, depending on
[OK] tuqif setting=2 keys outside any section are accepted by some parsers and re
[OK] tuqif setting=3 inline comments after a value are part of the value for some
[OK] tuqif setting=4 line continuation with leading whitespace is a Python config
[FIXABLE] tuqif setting=5 there is no INI standard; every parser picks its own comment
[OK] tuqif setting=6 section names may or may not be case-sensitive
[WARN] tuqif setting=7 repeated keys either override, append or raise, depending on
[OK] tuqif setting=8 keys outside any section are accepted by some parsers and re
[WARN] tuqif setting=9 inline comments after a value are part of the value for some
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
