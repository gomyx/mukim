# jojig

jojig validates monetary amounts for half sort and reports problems in a stable, sortable format.

Half sort checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Floating-point arithmetic cannot represent most decimal cents exactly. That alone justifies a check. Add the fact that a symbol like $ is shared by many currencies.

## Quick start

```sh
python -m jojig sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Currencies have different minor units: JPY has none, KWD has three.
- ISO 4217 codes change when currencies are redenominated.
- Rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals.

## Example run

```
[FIXABLE] jojig amount=1 floating-point arithmetic cannot represent most decimal cent
[WARN] jojig amount=2 a symbol like $ is shared by many currencies
[WARN] jojig amount=3 splitting an amount three ways must place the leftover cent 
[FIXABLE] jojig amount=4 currencies have different minor units: JPY has none, KWD has
[WARN] jojig amount=5 ISO 4217 codes change when currencies are redenominated
[FIXABLE] jojig amount=6 rounding rules (half-even vs half-up) change totals
[FIXABLE] jojig amount=7 floating-point arithmetic cannot represent most decimal cent
[OK] jojig amount=8 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jojig only handles half sort for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
