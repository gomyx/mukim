# nugep

nugep validates archives for central fix and reports problems in a stable, sortable format.

Central fix checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m nugep sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Tar stores Unix permissions and owners that zip usually does not. That alone justifies a check. Add the fact that timestamps in zip have two-second resolution and no time zone.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- The central directory at the end of a zip is the authoritative index.
- Entries with ../ in the name can write outside the target directory (zip slip).
- A small archive can expand to a huge size (decompression bombs).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip). A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[WARN] nugep entry=1 tar stores Unix permissions and owners that zip usually does
[OK] nugep entry=2 timestamps in zip have two-second resolution and no time zon
[OK] nugep entry=3 the central directory at the end of a zip is the authoritati
[WARN] nugep entry=4 entries with ../ in the name can write outside the target di
[OK] nugep entry=5 a small archive can expand to a huge size (decompression bom
[OK] nugep entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] nugep entry=7 tar stores Unix permissions and owners that zip usually does
[FIXABLE] nugep entry=8 timestamps in zip have two-second resolution and no time zon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
