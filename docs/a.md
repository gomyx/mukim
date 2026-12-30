# sitig

Use sitig when you want dir watch on archives to fail loudly in CI instead of quietly in production.

Dir watch checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: the central directory at the end of a zip is the authoritative index. Example two: tar stores Unix permissions and owners that zip usually does not.

## Quick start

```sh
python -m sitig sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- A small archive can expand to a huge size (decompression bombs).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Entries with ../ in the name can write outside the target directory (zip slip).
- Timestamps in zip have two-second resolution and no time zone.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N entrys |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[WARN] sitig entry=1 the central directory at the end of a zip is the authoritati
[WARN] sitig entry=2 tar stores Unix permissions and owners that zip usually does
[FIXABLE] sitig entry=3 a small archive can expand to a huge size (decompression bom
[WARN] sitig entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] sitig entry=5 entries with ../ in the name can write outside the target di
[OK] sitig entry=6 timestamps in zip have two-second resolution and no time zon
[FIXABLE] sitig entry=7 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sitig only handles dir watch for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
