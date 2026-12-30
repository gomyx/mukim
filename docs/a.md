# serax

Use serax when you want region map on locale identifiers to fail loudly in CI instead of quietly in production.

Region map checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m serax sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: BCP 47 tags use hyphens while POSIX locales use underscores; and separately, sorting order depends on locale, not on code point order.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Fallback chains decide what a user sees when a translation is missing.
- Plural rules vary: some languages have six plural forms.
- Number formatting swaps comma and period between locales.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales.

## Example run

```
[FIXABLE] serax locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] serax locale=2 sorting order depends on locale, not on code point order
[OK] serax locale=3 script subtags like zh-Hant matter more than region for Chin
[WARN] serax locale=4 fallback chains decide what a user sees when a translation i
[WARN] serax locale=5 plural rules vary: some languages have six plural forms
[OK] serax locale=6 number formatting swaps comma and period between locales
[OK] serax locale=7 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] serax locale=8 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
