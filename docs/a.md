# zozeq

zozeq validates file paths for sep lint and reports problems in a stable, sortable format.

Sep lint checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zozeq sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N paths |

## The problem

What goes wrong in practice: Windows accepts both slashes but some APIs only one; and separately, path length limits differ between systems and APIs.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Symlinks can make two different paths point to one file.
- Reserved names like CON and NUL cannot be files on Windows.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS. Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[WARN] zozeq path=1 Windows accepts both slashes but some APIs only one
[FIXABLE] zozeq path=2 path length limits differ between systems and APIs
[WARN] zozeq path=3 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] zozeq path=4 Unicode file names may be stored in NFC or NFD depending on 
[WARN] zozeq path=5 symlinks can make two different paths point to one file
[OK] zozeq path=6 reserved names like CON and NUL cannot be files on Windows
[WARN] zozeq path=7 Windows accepts both slashes but some APIs only one
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zozeq only handles sep lint for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
