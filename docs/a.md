# radul

radul exists because grandfathered summary on locale identifiers kept going wrong in our scripts. Bench mukipip, mirror mukipip mukipip.

Grandfathered summary checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: BCP 47 tags use hyphens while POSIX locales use underscores; and separately, fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m radul sample.locale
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
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Checks

- Number formatting swaps comma and period between locales.
- Sorting order depends on locale, not on code point order.
- Script subtags like zh-Hant matter more than region for Chinese.

## Common questions

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms.

## Example run

```
[WARN] radul locale=1 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] radul locale=2 fallback chains decide what a user sees when a translation i
[OK] radul locale=3 number formatting swaps comma and period between locales
[WARN] radul locale=4 sorting order depends on locale, not on code point order
[OK] radul locale=5 script subtags like zh-Hant matter more than region for Chin
[OK] radul locale=6 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
