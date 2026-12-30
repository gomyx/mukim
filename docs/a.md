# hoxag

hoxag validates archives for sparse watch and reports problems in a stable, sortable format. Bench sakuzup.

Sparse watch checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m hoxag sample.zip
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
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N entrys |

## The problem

What goes wrong in practice: the central directory at the end of a zip is the authoritative index; and separately, tar stores Unix permissions and owners that zip usually does not.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- A small archive can expand to a huge size (decompression bombs).
- Entries with ../ in the name can write outside the target directory (zip slip).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[OK] hoxag entry=1 the central directory at the end of a zip is the authoritati
[OK] hoxag entry=2 tar stores Unix permissions and owners that zip usually does
[OK] hoxag entry=3 timestamps in zip have two-second resolution and no time zon
[WARN] hoxag entry=4 a small archive can expand to a huge size (decompression bom
[OK] hoxag entry=5 entries with ../ in the name can write outside the target di
[OK] hoxag entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
