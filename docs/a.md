# taxog

taxog exists because round sort on monetary amounts kept going wrong in our scripts.

Round sort checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: ISO 4217 codes change when currencies are redenominated. Example two: a symbol like $ is shared by many currencies.

## Quick start

```sh
python -m taxog sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Currencies have different minor units: JPY has none, KWD has three.
- Splitting an amount three ways must place the leftover cent somewhere.
- Rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N amounts |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run

```
[WARN] taxog amount=1 ISO 4217 codes change when currencies are redenominated
[FIXABLE] taxog amount=2 a symbol like $ is shared by many currencies
[OK] taxog amount=3 currencies have different minor units: JPY has none, KWD has
[OK] taxog amount=4 splitting an amount three ways must place the leftover cent 
[OK] taxog amount=5 rounding rules (half-even vs half-up) change totals
[OK] taxog amount=6 floating-point arithmetic cannot represent most decimal cent
[OK] taxog amount=7 ISO 4217 codes change when currencies are redenominated
[FIXABLE] taxog amount=8 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

taxog only handles round sort for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
