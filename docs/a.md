# gipah

Use gipah when you want region fix on locale identifiers to fail loudly in CI instead of quietly in production.

Region fix checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Script subtags like zh-Hant matter more than region for Chinese. That alone justifies a check. Add the fact that BCP 47 tags use hyphens while POSIX locales use underscores.

## Quick start

```sh
python -m gipah sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Plural rules vary: some languages have six plural forms.
- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.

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
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[WARN] gipah locale=1 script subtags like zh-Hant matter more than region for Chin
[OK] gipah locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] gipah locale=3 plural rules vary: some languages have six plural forms
[FIXABLE] gipah locale=4 sorting order depends on locale, not on code point order
[OK] gipah locale=5 number formatting swaps comma and period between locales
[FIXABLE] gipah locale=6 fallback chains decide what a user sees when a translation i
[FIXABLE] gipah locale=7 script subtags like zh-Hant matter more than region for Chin
[OK] gipah locale=8 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] gipah locale=9 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

gipah only handles region fix for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
