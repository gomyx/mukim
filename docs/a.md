# hewum

hewum exists because invoice score on monetary amounts kept going wrong in our scripts.

Invoice score checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m hewum sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N amounts |

## The problem

Rounding rules (half-even vs half-up) change totals. That alone justifies a check. Add the fact that floating-point arithmetic cannot represent most decimal cents exactly.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Currencies have different minor units: JPY has none, KWD has three.
- A symbol like $ is shared by many currencies.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[FIXABLE] hewum amount=1 rounding rules (half-even vs half-up) change totals
[OK] hewum amount=2 floating-point arithmetic cannot represent most decimal cent
[WARN] hewum amount=3 splitting an amount three ways must place the leftover cent 
[OK] hewum amount=4 currencies have different minor units: JPY has none, KWD has
[WARN] hewum amount=5 a symbol like $ is shared by many currencies
[OK] hewum amount=6 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hewum only handles invoice score for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
