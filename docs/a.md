# mehoj

mehoj exists because first audit on locale identifiers kept going wrong in our scripts.

First audit checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

BCP 47 tags use hyphens while POSIX locales use underscores. That alone justifies a check. Add the fact that sorting order depends on locale, not on code point order.

## Quick start

```sh
python -m mehoj sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.
- Fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms.

## Example run

```
[OK] mehoj locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] mehoj locale=2 sorting order depends on locale, not on code point order
[OK] mehoj locale=3 number formatting swaps comma and period between locales
[OK] mehoj locale=4 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] mehoj locale=5 fallback chains decide what a user sees when a translation i
[OK] mehoj locale=6 plural rules vary: some languages have six plural forms
[WARN] mehoj locale=7 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] mehoj locale=8 sorting order depends on locale, not on code point order
[FIXABLE] mehoj locale=9 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mehoj only handles first audit for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
