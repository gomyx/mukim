# xixaz

xixaz validates monetary amounts for minor diff and reports problems in a stable, sortable format.

Minor diff checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xixaz sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## The problem

What goes wrong in practice: ISO 4217 codes change when currencies are redenominated; and separately, currencies have different minor units: JPY has none, KWD has three.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- A symbol like $ is shared by many currencies.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[OK] xixaz amount=1 ISO 4217 codes change when currencies are redenominated
[WARN] xixaz amount=2 currencies have different minor units: JPY has none, KWD has
[WARN] xixaz amount=3 rounding rules (half-even vs half-up) change totals
[FIXABLE] xixaz amount=4 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] xixaz amount=5 a symbol like $ is shared by many currencies
[FIXABLE] xixaz amount=6 splitting an amount three ways must place the leftover cent 
[OK] xixaz amount=7 ISO 4217 codes change when currencies are redenominated
[WARN] xixaz amount=8 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
