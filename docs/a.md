# xubim

xubim validates archives for slip summary and reports problems in a stable, sortable format.

Slip summary checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xubim sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## The problem

Tar stores Unix permissions and owners that zip usually does not. That alone justifies a check. Add the fact that a small archive can expand to a huge size (decompression bombs).

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- The central directory at the end of a zip is the authoritative index.
- Entries with ../ in the name can write outside the target directory (zip slip).

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Tar stores Unix permissions and owners that zip usually does not. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[FIXABLE] xubim entry=1 tar stores Unix permissions and owners that zip usually does
[WARN] xubim entry=2 a small archive can expand to a huge size (decompression bom
[WARN] xubim entry=3 timestamps in zip have two-second resolution and no time zon
[WARN] xubim entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] xubim entry=5 the central directory at the end of a zip is the authoritati
[FIXABLE] xubim entry=6 entries with ../ in the name can write outside the target di
[WARN] xubim entry=7 tar stores Unix permissions and owners that zip usually does
[FIXABLE] xubim entry=8 a small archive can expand to a huge size (decompression bom
[OK] xubim entry=9 timestamps in zip have two-second resolution and no time zon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
