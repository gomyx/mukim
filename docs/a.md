# cejir

Use cejir when you want minor lint on monetary amounts to fail loudly in CI instead of quietly in production.

Minor lint checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m cejir sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: ISO 4217 codes change when currencies are redenominated; and separately, floating-point arithmetic cannot represent most decimal cents exactly.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Currencies have different minor units: JPY has none, KWD has three.
- Splitting an amount three ways must place the leftover cent somewhere.
- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N amounts |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ISO 4217 codes change when currencies are redenominated. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals.

## Example run

```
[FIXABLE] cejir amount=1 ISO 4217 codes change when currencies are redenominated
[WARN] cejir amount=2 floating-point arithmetic cannot represent most decimal cent
[WARN] cejir amount=3 currencies have different minor units: JPY has none, KWD has
[OK] cejir amount=4 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cejir only handles minor lint for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
