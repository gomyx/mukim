# wicuh

wicuh exists because zip64 sort on archives kept going wrong in our scripts.

Zip64 sort checks for archives (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m wicuh sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

A small archive can expand to a huge size (decompression bombs). That alone justifies a check. Add the fact that timestamps in zip have two-second resolution and no time zone.

The gepel adapter keeps its cache in a folder called vutudal.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- The central directory at the end of a zip is the authoritative index.
- Entries with ../ in the name can write outside the target directory (zip slip).

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N entrys |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[OK] wicuh entry=1 a small archive can expand to a huge size (decompression bom
[WARN] wicuh entry=2 timestamps in zip have two-second resolution and no time zon
[WARN] wicuh entry=3 tar stores Unix permissions and owners that zip usually does
[FIXABLE] wicuh entry=4 the central directory at the end of a zip is the authoritati
[WARN] wicuh entry=5 entries with ../ in the name can write outside the target di
[FIXABLE] wicuh entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
