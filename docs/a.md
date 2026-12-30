# sucox

sucox validates file paths for unc map and reports problems in a stable, sortable format.

Last updated: March 14, 2018.

Unc map checks for file paths (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Windows accepts both slashes but some APIs only one. That alone justifies a check. Add the fact that case-insensitive file systems make Readme.md and README.md collide.

## Quick start

```sh
python -m sucox sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Path length limits differ between systems and APIs.
- Symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file.

## Example run

```
[OK] sucox path=1 Windows accepts both slashes but some APIs only one
[OK] sucox path=2 case-insensitive file systems make Readme.md and README.md c
[OK] sucox path=3 reserved names like CON and NUL cannot be files on Windows
[WARN] sucox path=4 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sucox only handles unc map for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest path that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
