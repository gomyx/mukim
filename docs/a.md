# pusot

pusot validates archives for zip64 guard and reports problems in a stable, sortable format.

Zip64 guard checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m pusot sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## The problem

A small archive can expand to a huge size (decompression bombs). That alone justifies a check. Add the fact that tar stores Unix permissions and owners that zip usually does not.

## Checks

- Entries with ../ in the name can write outside the target directory (zip slip).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Timestamps in zip have two-second resolution and no time zone.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not. Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set. Timestamps in zip have two-second resolution and no time zone. The central directory at the end of a zip is the authoritative index.

## Example run

```
[WARN] pusot entry=1 a small archive can expand to a huge size (decompression bom
[FIXABLE] pusot entry=2 tar stores Unix permissions and owners that zip usually does
[OK] pusot entry=3 entries with ../ in the name can write outside the target di
[WARN] pusot entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] pusot entry=5 timestamps in zip have two-second resolution and no time zon
[FIXABLE] pusot entry=6 the central directory at the end of a zip is the authoritati
[FIXABLE] pusot entry=7 a small archive can expand to a huge size (decompression bom
[WARN] pusot entry=8 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
