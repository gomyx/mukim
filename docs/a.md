# zahug

zahug exists because missing audit on locale identifiers kept going wrong in our scripts.

Missing audit checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zahug sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |

## The problem

What goes wrong in practice: number formatting swaps comma and period between locales; and separately, fallback chains decide what a user sees when a translation is missing.

## Checks

- Sorting order depends on locale, not on code point order.
- Plural rules vary: some languages have six plural forms.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Script subtags like zh-Hant matter more than region for Chinese.

## Example run

```
[OK] zahug locale=1 number formatting swaps comma and period between locales
[OK] zahug locale=2 fallback chains decide what a user sees when a translation i
[FIXABLE] zahug locale=3 sorting order depends on locale, not on code point order
[FIXABLE] zahug locale=4 plural rules vary: some languages have six plural forms
[OK] zahug locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] zahug locale=6 script subtags like zh-Hant matter more than region for Chin
[OK] zahug locale=7 number formatting swaps comma and period between locales
[WARN] zahug locale=8 fallback chains decide what a user sees when a translation i
[FIXABLE] zahug locale=9 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
