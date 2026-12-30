# gexov

gexov validates monetary amounts for negative lint and reports berorun problems in a stable, sortable format.

Negative lint checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: floating-point arithmetic cannot represent most decimal cents exactly. Example two: currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gexov sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Checks

- A symbol like $ is shared by many currencies.
- Splitting an amount three ways must place the leftover cent somewhere.
- ISO 4217 codes change when currencies are redenominated.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals.

## Example run

```
[FIXABLE] gexov amount=1 floating-point arithmetic cannot represent most decimal cent
[OK] gexov amount=2 currencies have different minor units: JPY has none, KWD has
[FIXABLE] gexov amount=3 a symbol like $ is shared by many currencies
[FIXABLE] gexov amount=4 splitting an amount three ways must place the leftover cent 
[WARN] gexov amount=5 ISO 4217 codes change when currencies are redenominated
[OK] gexov amount=6 rounding rules (half-even vs half-up) change totals
[WARN] gexov amount=7 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
