# zovat

zovat validates locale identifiers for number stats and reports problems in a stable, sortable format. It runs 3,322 checks.

Number stats checks for locale identifiers (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: BCP 47 tags use hyphens while POSIX locales use underscores. Example two: plural rules vary: some languages have six plural forms.

## Quick start

```sh
python -m zovat sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Sorting order depends on locale, not on code point order.
- Fallback chains decide what a user sees when a translation is missing.
- Script subtags like zh-Hant matter more than region for Chinese.
- Number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales.

## Example run

```
[FIXABLE] zovat locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] zovat locale=2 plural rules vary: some languages have six plural forms
[FIXABLE] zovat locale=3 sorting order depends on locale, not on code point order
[OK] zovat locale=4 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zovat only handles number stats for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest locale that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
