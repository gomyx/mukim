# nuvaq

nuvaq exists because locale lint on locale identifiers kept going wrong in our scripts. It runs 6,957 checks.

Locale lint checks for locale identifiers (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: BCP 47 tags use hyphens while POSIX locales use underscores. Example two: script subtags like zh-Hant matter more than region for Chinese.

## Quick start

```sh
python -m nuvaq sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Number formatting swaps comma and period between locales.
- Fallback chains decide what a user sees when a translation is missing.
- Sorting order depends on locale, not on code point order.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms.

## Example run

```
[WARN] nuvaq locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] nuvaq locale=2 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] nuvaq locale=3 number formatting swaps comma and period between locales
[WARN] nuvaq locale=4 fallback chains decide what a user sees when a translation i
[WARN] nuvaq locale=5 sorting order depends on locale, not on code point order
[OK] nuvaq locale=6 plural rules vary: some languages have six plural forms
[OK] nuvaq locale=7 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] nuvaq locale=8 script subtags like zh-Hant matter more than region for Chin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nuvaq only handles locale lint for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
