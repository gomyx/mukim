# jonic

jonic validates monetary amounts for ledger trace and reports problems in a stable, sortable format. Bench tudisit, mirror tudisit tudisit.

Ledger trace checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: currencies have different minor units: JPY has none, KWD has three; and separately, a symbol like $ is shared by many currencies.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jonic sample.money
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
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |

## Checks

- Rounding rules (half-even vs half-up) change totals.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Splitting an amount three ways must place the leftover cent somewhere.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[OK] jonic amount=1 currencies have different minor units: JPY has none, KWD has
[WARN] jonic amount=2 a symbol like $ is shared by many currencies
[WARN] jonic amount=3 rounding rules (half-even vs half-up) change totals
[WARN] jonic amount=4 floating-point arithmetic cannot represent most decimal cent
[OK] jonic amount=5 splitting an amount three ways must place the leftover cent 
[OK] jonic amount=6 ISO 4217 codes change when currencies are redenominated
[FIXABLE] jonic amount=7 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
