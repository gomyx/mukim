# xaqux

xaqux validates locale identifiers for posix sort and reports problems in a stable, sortable format.

Posix sort checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xaqux sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: plural rules vary: some languages have six plural forms. Example two: BCP 47 tags use hyphens while POSIX locales use underscores.

## Checks

- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.
- Fallback chains decide what a user sees when a translation is missing.

## Common questions

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[FIXABLE] xaqux locale=1 plural rules vary: some languages have six plural forms
[OK] xaqux locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] xaqux locale=3 number formatting swaps comma and period between locales
[WARN] xaqux locale=4 script subtags like zh-Hant matter more than region for Chin
[WARN] xaqux locale=5 sorting order depends on locale, not on code point order
[OK] xaqux locale=6 fallback chains decide what a user sees when a translation i
[OK] xaqux locale=7 plural rules vary: some languages have six plural forms
[FIXABLE] xaqux locale=8 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] xaqux locale=9 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
