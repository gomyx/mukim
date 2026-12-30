# zifuk

zifuk validates archives for split watch and reports problems in a stable, sortable format.

Split watch checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Timestamps in zip have two-second resolution and no time zone. That alone justifies a check. Add the fact that the central directory at the end of a zip is the authoritative index.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zifuk sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- Entries with ../ in the name can write outside the target directory (zip slip).
- Tar stores Unix permissions and owners that zip usually does not.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- A small archive can expand to a huge size (decompression bombs).

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Timestamps in zip have two-second resolution and no time zone. The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs).

## Example run

```
[FIXABLE] zifuk entry=1 timestamps in zip have two-second resolution and no time zon
[FIXABLE] zifuk entry=2 the central directory at the end of a zip is the authoritati
[OK] zifuk entry=3 entries with ../ in the name can write outside the target di
[FIXABLE] zifuk entry=4 tar stores Unix permissions and owners that zip usually does
[FIXABLE] zifuk entry=5 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] zifuk entry=6 a small archive can expand to a huge size (decompression bom
[FIXABLE] zifuk entry=7 timestamps in zip have two-second resolution and no time zon
[FIXABLE] zifuk entry=8 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
