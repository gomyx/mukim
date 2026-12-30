# qakos

qakos exists because price stats on monetary amounts kept going wrong in our scripts.

Price stats checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: splitting an amount three ways must place the leftover cent somewhere; and separately, floating-point arithmetic cannot represent most decimal cents exactly.

## Quick start

```sh
python -m qakos sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[OK] qakos amount=1 splitting an amount three ways must place the leftover cent 
[FIXABLE] qakos amount=2 floating-point arithmetic cannot represent most decimal cent
[OK] qakos amount=3 ISO 4217 codes change when currencies are redenominated
[FIXABLE] qakos amount=4 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qakos only handles price stats for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest amount that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
