# caxac

caxac exists because interest watch on monetary amounts kept going wrong in our scripts.

Interest watch checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m caxac sample.money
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
| `--first N` | check only the first N amounts |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

Edge cases drive this project. Example one: currencies have different minor units: JPY has none, KWD has three. Example two: ISO 4217 codes change when currencies are redenominated.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- Splitting an amount three ways must place the leftover cent somewhere.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- A symbol like $ is shared by many currencies.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies.

## Example run

```
[WARN] caxac amount=1 currencies have different minor units: JPY has none, KWD has
[FIXABLE] caxac amount=2 ISO 4217 codes change when currencies are redenominated
[WARN] caxac amount=3 rounding rules (half-even vs half-up) change totals
[WARN] caxac amount=4 splitting an amount three ways must place the leftover cent 
[WARN] caxac amount=5 floating-point arithmetic cannot represent most decimal cent
[WARN] caxac amount=6 a symbol like $ is shared by many currencies
[FIXABLE] caxac amount=7 currencies have different minor units: JPY has none, KWD has
[FIXABLE] caxac amount=8 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

caxac only handles interest watch for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
