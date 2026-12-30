# wihat

wihat validates file paths for reserved report and reports problems in a stable, sortable format.

Reserved report checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m wihat sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: symlinks can make two different paths point to one file. Example two: case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Windows accepts both slashes but some APIs only one.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Reserved names like CON and NUL cannot be files on Windows.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs.

## Example run

```
[FIXABLE] wihat path=1 symlinks can make two different paths point to one file
[OK] wihat path=2 case-insensitive file systems make Readme.md and README.md c
[OK] wihat path=3 Windows accepts both slashes but some APIs only one
[OK] wihat path=4 Unicode file names may be stored in NFC or NFD depending on 
[WARN] wihat path=5 reserved names like CON and NUL cannot be files on Windows
[OK] wihat path=6 path length limits differ between systems and APIs
[FIXABLE] wihat path=7 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wihat only handles reserved report for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
