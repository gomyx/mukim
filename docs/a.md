# sexip

sexip validates file paths for url stats and reports problems in a stable, sortable format.

Url stats checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: case-insensitive file systems make Readme.md and README.md collide. Example two: Windows accepts both slashes but some APIs only one.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m sexip sample.path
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
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Path length limits differ between systems and APIs.
- Reserved names like CON and NUL cannot be files on Windows.
- Symlinks can make two different paths point to one file.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file.

## Example run

```
[WARN] sexip path=1 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] sexip path=2 Windows accepts both slashes but some APIs only one
[FIXABLE] sexip path=3 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] sexip path=4 path length limits differ between systems and APIs
[WARN] sexip path=5 reserved names like CON and NUL cannot be files on Windows
[OK] sexip path=6 symlinks can make two different paths point to one file
[WARN] sexip path=7 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] sexip path=8 Windows accepts both slashes but some APIs only one
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
