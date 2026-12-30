# ruzav

ruzav validates locale identifiers for plural score and reports problems in a stable, sortable format.

Plural score checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: number formatting swaps comma and period between locales; and separately, sorting order depends on locale, not on code point order.

## Quick start

```sh
python -m ruzav sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Fallback chains decide what a user sees when a translation is missing.
- Plural rules vary: some languages have six plural forms.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms.

## Example run

```
[OK] ruzav locale=1 number formatting swaps comma and period between locales
[OK] ruzav locale=2 sorting order depends on locale, not on code point order
[WARN] ruzav locale=3 script subtags like zh-Hant matter more than region for Chin
[WARN] ruzav locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] ruzav locale=5 fallback chains decide what a user sees when a translation i
[OK] ruzav locale=6 plural rules vary: some languages have six plural forms
[WARN] ruzav locale=7 number formatting swaps comma and period between locales
[FIXABLE] ruzav locale=8 sorting order depends on locale, not on code point order
[FIXABLE] ruzav locale=9 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
