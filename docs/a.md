# jekiq

jekiq exists because unc watch on file paths kept going wrong in our scripts.

Unc watch checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Unicode file names may be stored in NFC or NFD depending on the OS. That alone justifies a check. Add the fact that reserved names like CON and NUL cannot be files on Windows.

## Quick start

```sh
python -m jekiq sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Path length limits differ between systems and APIs.
- Case-insensitive file systems make Readme.md and README.md collide.
- Symlinks can make two different paths point to one file.
- Windows accepts both slashes but some APIs only one.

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
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one.

## Example run

```
[OK] jekiq path=1 Unicode file names may be stored in NFC or NFD depending on 
[WARN] jekiq path=2 reserved names like CON and NUL cannot be files on Windows
[OK] jekiq path=3 path length limits differ between systems and APIs
[FIXABLE] jekiq path=4 case-insensitive file systems make Readme.md and README.md c
[OK] jekiq path=5 symlinks can make two different paths point to one file
[OK] jekiq path=6 Windows accepts both slashes but some APIs only one
[FIXABLE] jekiq path=7 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] jekiq path=8 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jekiq only handles unc watch for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
