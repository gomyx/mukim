# tajam

tajam validates monetary amounts for sum report and reports problems in a stable, sortable format.

Sum report checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m tajam sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: rounding rules (half-even vs half-up) change totals. Example two: a symbol like $ is shared by many currencies.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Currencies have different minor units: JPY has none, KWD has three.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Splitting an amount three ways must place the leftover cent somewhere.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[OK] tajam amount=1 rounding rules (half-even vs half-up) change totals
[WARN] tajam amount=2 a symbol like $ is shared by many currencies
[FIXABLE] tajam amount=3 currencies have different minor units: JPY has none, KWD has
[FIXABLE] tajam amount=4 floating-point arithmetic cannot represent most decimal cent
[WARN] tajam amount=5 splitting an amount three ways must place the leftover cent 
[FIXABLE] tajam amount=6 ISO 4217 codes change when currencies are redenominated
[OK] tajam amount=7 rounding rules (half-even vs half-up) change totals
[FIXABLE] tajam amount=8 a symbol like $ is shared by many currencies
[FIXABLE] tajam amount=9 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
