# torid

Use torid when you want decimal watch on locale identifiers to fail loudly in CI instead of quietly in production.

Decimal watch checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m torid sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

BCP 47 tags use hyphens while POSIX locales use underscores. That alone justifies a check. Add the fact that plural rules vary: some languages have six plural forms.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.
- Fallback chains decide what a user sees when a translation is missing.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[OK] torid locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] torid locale=2 plural rules vary: some languages have six plural forms
[OK] torid locale=3 script subtags like zh-Hant matter more than region for Chin
[WARN] torid locale=4 sorting order depends on locale, not on code point order
[FIXABLE] torid locale=5 number formatting swaps comma and period between locales
[FIXABLE] torid locale=6 fallback chains decide what a user sees when a translation i
[WARN] torid locale=7 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] torid locale=8 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
