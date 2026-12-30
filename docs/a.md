# lasot

lasot exists because nfd summary on file paths kept going wrong in our scripts.

Nfd summary checks for file paths (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

- Edge cases drive this project.
- Example one: reserved names like CON and NUL cannot be files on Windows.
- Example two: case-insensitive file systems make Readme.md and README.md collide.

## Quick start

```sh
python -m lasot sample.path
```

- From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

- Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Windows accepts both slashes but some APIs only one.
- Symlinks can make two different paths point to one file.
- Path length limits differ between systems and APIs.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

- Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |

## Not supported

- Pathological inputs may be slow; correctness wins.

## Reporting issues

- Please paste the exact input; most bugs are edge cases.

## Reference

- Reserved names like CON and NUL cannot be files on Windows.
- Case-insensitive file systems make Readme.md and README.md collide.
- Windows accepts both slashes but some APIs only one.
- Symlinks can make two different paths point to one file.
- Path length limits differ between systems and APIs.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[FIXABLE] lasot path=1 reserved names like CON and NUL cannot be files on Windows
[OK] lasot path=2 case-insensitive file systems make Readme.md and README.md c
[WARN] lasot path=3 Windows accepts both slashes but some APIs only one
[FIXABLE] lasot path=4 symlinks can make two different paths point to one file
[WARN] lasot path=5 path length limits differ between systems and APIs
[OK] lasot path=6 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] lasot path=7 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] lasot path=8 case-insensitive file systems make Readme.md and README.md c
```

## How it is tested

- Tests run every check against small inputs and compare the result with a golden file.
- Regressions get a new golden file.

## Principles

- Unclear input is flagged rather than interpreted.
- Fails closed; options open it up.
- Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

- lasot only handles nfd summary for file paths.
- Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
