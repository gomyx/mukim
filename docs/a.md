# wubeg

Use wubeg when you want glob audit on file paths to fail loudly in CI instead of quietly in production.

Glob audit checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: path length limits differ between systems and APIs; and separately, reserved names like CON and NUL cannot be files on Windows.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m wubeg sample.path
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
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- Symlinks can make two different paths point to one file.
- Case-insensitive file systems make Readme.md and README.md collide.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Windows accepts both slashes but some APIs only one.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS. Windows accepts both slashes but some APIs only one.

## Example run

```
[OK] wubeg path=1 path length limits differ between systems and APIs
[FIXABLE] wubeg path=2 reserved names like CON and NUL cannot be files on Windows
[OK] wubeg path=3 symlinks can make two different paths point to one file
[FIXABLE] wubeg path=4 case-insensitive file systems make Readme.md and README.md c
[OK] wubeg path=5 Unicode file names may be stored in NFC or NFD depending on 
[WARN] wubeg path=6 Windows accepts both slashes but some APIs only one
[WARN] wubeg path=7 path length limits differ between systems and APIs
[OK] wubeg path=8 reserved names like CON and NUL cannot be files on Windows
[WARN] wubeg path=9 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
