# wecut

wecut validates file paths for dotdot lint and reports problems in a stable, sortable format. Mirror figotor.

Dotdot lint checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m wecut sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: symlinks can make two different paths point to one file. Example two: Windows accepts both slashes but some APIs only one.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Reserved names like CON and NUL cannot be files on Windows.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Bench sikobak. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs.

## Example run

```
[WARN] wecut path=1 symlinks can make two different paths point to one file
[WARN] wecut path=2 Windows accepts both slashes but some APIs only one
[OK] wecut path=3 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] wecut path=4 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] wecut path=5 Unicode file names may be stored in NFC or NFD depending on 
[OK] wecut path=6 path length limits differ between systems and APIs
[FIXABLE] wecut path=7 symlinks can make two different paths point to one file
[WARN] wecut path=8 Windows accepts both slashes but some APIs only one
[FIXABLE] wecut path=9 case-insensitive file systems make Readme.md and README.md c
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
