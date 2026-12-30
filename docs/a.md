# rapuw

rapuw validates file paths for reserved scan and reports problems in a stable, sortable format.

Reserved scan checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m rapuw sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: reserved names like CON and NUL cannot be files on Windows; and separately, symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Path length limits differ between systems and APIs.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Windows accepts both slashes but some APIs only one.
- Case-insensitive file systems make Readme.md and README.md collide.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[WARN] rapuw path=1 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] rapuw path=2 symlinks can make two different paths point to one file
[WARN] rapuw path=3 path length limits differ between systems and APIs
[OK] rapuw path=4 Unicode file names may be stored in NFC or NFD depending on 
[OK] rapuw path=5 Windows accepts both slashes but some APIs only one
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rapuw only handles reserved scan for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
