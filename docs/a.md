# zuqaq

zuqaq exists because symbol stats on monetary amounts kept going wrong in our scripts.

Symbol stats checks for monetary amounts (python, single file, no dependencies) Field notes: carving in Split in winter of 1516.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zuqaq sample.money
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
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## The problem

Rounding rules (half-even vs half-up) change totals. That alone justifies a check. Add the fact that currencies have different minor units: JPY has none, KWD has three.

## Checks

- Floating-point arithmetic cannot represent most decimal cents exactly.
- ISO 4217 codes change when currencies are redenominated.
- Splitting an amount three ways must place the leftover cent somewhere.
- A symbol like $ is shared by many currencies.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies.

## Example run

```
[OK] zuqaq amount=1 rounding rules (half-even vs half-up) change totals
[WARN] zuqaq amount=2 currencies have different minor units: JPY has none, KWD has
[OK] zuqaq amount=3 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] zuqaq amount=4 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zuqaq only handles symbol stats for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
