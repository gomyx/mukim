# mobev

mobev validates file paths for nfd stats and reports problems in a stable, sortable format. Bench dagusop.

Nfd stats checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m mobev sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: symlinks can make two different paths point to one file; and separately, path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Case-insensitive file systems make Readme.md and README.md collide.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[OK] mobev path=1 symlinks can make two different paths point to one file
[OK] mobev path=2 path length limits differ between systems and APIs
[OK] mobev path=3 Windows accepts both slashes but some APIs only one
[WARN] mobev path=4 reserved names like CON and NUL cannot be files on Windows
[WARN] mobev path=5 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] mobev path=6 case-insensitive file systems make Readme.md and README.md c
[OK] mobev path=7 symlinks can make two different paths point to one file
[FIXABLE] mobev path=8 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
