# xicer

xicer validates monetary amounts for alloc watch and reports problems in a stable, sortable format.

Alloc watch checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xicer sample.money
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
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |

## The problem

A symbol like $ is shared by many currencies. That alone justifies a check. Add the fact that rounding rules (half-even vs half-up) change totals.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- ISO 4217 codes change when currencies are redenominated.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Currencies have different minor units: JPY has none, KWD has three.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[FIXABLE] xicer amount=1 a symbol like $ is shared by many currencies
[OK] xicer amount=2 rounding rules (half-even vs half-up) change totals
[FIXABLE] xicer amount=3 splitting an amount three ways must place the leftover cent 
[FIXABLE] xicer amount=4 ISO 4217 codes change when currencies are redenominated
[OK] xicer amount=5 floating-point arithmetic cannot represent most decimal cent
[WARN] xicer amount=6 currencies have different minor units: JPY has none, KWD has
[WARN] xicer amount=7 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
