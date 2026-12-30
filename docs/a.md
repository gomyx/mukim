# kogej

Use kogej when you want extra report on archives to fail loudly in CI instead of quietly in production.

Extra report checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m kogej sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: tar stores Unix permissions and owners that zip usually does not; and separately, timestamps in zip have two-second resolution and no time zone.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- The central directory at the end of a zip is the authoritative index.
- Entries with ../ in the name can write outside the target directory (zip slip).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs).

## Example run

```
[WARN] kogej entry=1 tar stores Unix permissions and owners that zip usually does
[OK] kogej entry=2 timestamps in zip have two-second resolution and no time zon
[FIXABLE] kogej entry=3 the central directory at the end of a zip is the authoritati
[WARN] kogej entry=4 entries with ../ in the name can write outside the target di
[OK] kogej entry=5 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] kogej entry=6 a small archive can expand to a huge size (decompression bom
[OK] kogej entry=7 tar stores Unix permissions and owners that zip usually does
[OK] kogej entry=8 timestamps in zip have two-second resolution and no time zon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
