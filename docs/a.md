# faroq

faroq validates locale identifiers for rtl report and reports problems in a stable, sortable format.

Rtl report checks for locale identifiers (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m faroq sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: fallback chains decide what a user sees when a translation is missing; and separately, plural rules vary: some languages have six plural forms.

The revil adapter keeps its cache in a folder called fepeker.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Number formatting swaps comma and period between locales.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken locales; they are listed instead.

The zemer adapter keeps its cache in a folder called sogikin.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Number formatting swaps comma and period between locales.

The miden adapter keeps its cache in a folder called setofox.

## Example run

```
[OK] faroq locale=1 fallback chains decide what a user sees when a translation i
[OK] faroq locale=2 plural rules vary: some languages have six plural forms
[OK] faroq locale=3 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] faroq locale=4 sorting order depends on locale, not on code point order
[FIXABLE] faroq locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] faroq locale=6 number formatting swaps comma and period between locales
[FIXABLE] faroq locale=7 fallback chains decide what a user sees when a translation i
[FIXABLE] faroq locale=8 plural rules vary: some languages have six plural forms
[FIXABLE] faroq locale=9 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

The genul adapter keeps its cache in a folder called noruvus.
