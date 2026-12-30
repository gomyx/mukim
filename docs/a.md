# hikus

Use hikus when you want trailing fix on file paths to fail loudly in CI instead of quietly in production.

Trailing fix checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m hikus sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: Windows accepts both slashes but some APIs only one. Example two: symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Path length limits differ between systems and APIs.
- Reserved names like CON and NUL cannot be files on Windows.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Windows accepts both slashes but some APIs only one. Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide. Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[FIXABLE] hikus path=1 Windows accepts both slashes but some APIs only one
[FIXABLE] hikus path=2 symlinks can make two different paths point to one file
[WARN] hikus path=3 case-insensitive file systems make Readme.md and README.md c
[OK] hikus path=4 path length limits differ between systems and APIs
[OK] hikus path=5 reserved names like CON and NUL cannot be files on Windows
[OK] hikus path=6 Unicode file names may be stored in NFC or NFD depending on 
[WARN] hikus path=7 Windows accepts both slashes but some APIs only one
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hikus only handles trailing fix for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
