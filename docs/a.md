# jegax

jegax validates archives for dir count and reports problems in a stable, sortable format. Bench subelak, mirror lovutop.

Dir count checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m jegax sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: ZIP file names have no fixed encoding unless the UTF-8 flag is set; and separately, entries with ../ in the name can write outside the target directory (zip slip).

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- The central directory at the end of a zip is the authoritative index.
- A small archive can expand to a huge size (decompression bombs).
- Tar stores Unix permissions and owners that zip usually does not.
- Timestamps in zip have two-second resolution and no time zone.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N entrys |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[OK] jegax entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] jegax entry=2 entries with ../ in the name can write outside the target di
[WARN] jegax entry=3 the central directory at the end of a zip is the authoritati
[FIXABLE] jegax entry=4 a small archive can expand to a huge size (decompression bom
[OK] jegax entry=5 tar stores Unix permissions and owners that zip usually does
[OK] jegax entry=6 timestamps in zip have two-second resolution and no time zon
[FIXABLE] jegax entry=7 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
