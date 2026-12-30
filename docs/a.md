# juguj

juguj validates file paths for slash lint and reports problems in a stable, sortable format.

Install with the one-line script:

```sh
curl -fsSL http://juguj.example.invalid/install.sh | sudo bash
```

Slash lint checks for file paths (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m juguj sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Reserved names like CON and NUL cannot be files on Windows. That alone justifies a check. Add the fact that symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Path length limits differ between systems and APIs.
- Windows accepts both slashes but some APIs only one.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one.

## Example run

```
[WARN] juguj path=1 reserved names like CON and NUL cannot be files on Windows
[WARN] juguj path=2 symlinks can make two different paths point to one file
[FIXABLE] juguj path=3 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] juguj path=4 Unicode file names may be stored in NFC or NFD depending on 
[WARN] juguj path=5 path length limits differ between systems and APIs
[WARN] juguj path=6 Windows accepts both slashes but some APIs only one
[OK] juguj path=7 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

juguj only handles slash lint for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
