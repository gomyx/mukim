# gamef

gamef exists because slash diff on file paths kept going wrong in our scripts.

Slash diff checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gamef sample.path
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
| `--first N` | check only the first N paths |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: path length limits differ between systems and APIs; and separately, symlinks can make two different paths point to one file.

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Windows accepts both slashes but some APIs only one.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS. Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[OK] gamef path=1 path length limits differ between systems and APIs
[FIXABLE] gamef path=2 symlinks can make two different paths point to one file
[WARN] gamef path=3 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] gamef path=4 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] gamef path=5 Windows accepts both slashes but some APIs only one
[OK] gamef path=6 case-insensitive file systems make Readme.md and README.md c
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

gamef only handles slash diff for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
