# bunef

bunef validates file paths for glob sort and reports problems in a stable, sortable format.

Glob sort checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: symlinks can make two different paths point to one file. Example two: Windows accepts both slashes but some APIs only one.

## Quick start

```sh
python -m bunef sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Case-insensitive file systems make Readme.md and README.md collide.
- Path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[FIXABLE] bunef path=1 symlinks can make two different paths point to one file
[WARN] bunef path=2 Windows accepts both slashes but some APIs only one
[WARN] bunef path=3 reserved names like CON and NUL cannot be files on Windows
[OK] bunef path=4 case-insensitive file systems make Readme.md and README.md c
[OK] bunef path=5 path length limits differ between systems and APIs
[OK] bunef path=6 Unicode file names may be stored in NFC or NFD depending on 
[OK] bunef path=7 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

bunef only handles glob sort for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
