# zekux

zekux exists because global diff on INI and config files kept going wrong in our scripts.

Global diff checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: keys outside any section are accepted by some parsers and rejected by others. Example two: there is no INI standard; every parser picks its own comment and escape rules.

## Quick start

```sh
python -m zekux sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Section names may or may not be case-sensitive.
- Inline comments after a value are part of the value for some parsers.
- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N settings |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature.

## Example run

```
[OK] zekux setting=1 keys outside any section are accepted by some parsers and re
[WARN] zekux setting=2 there is no INI standard; every parser picks its own comment
[OK] zekux setting=3 section names may or may not be case-sensitive
[OK] zekux setting=4 inline comments after a value are part of the value for some
[FIXABLE] zekux setting=5 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zekux only handles global diff for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
