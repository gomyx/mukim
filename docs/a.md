# hafip

Use hafip when you want extra fix on archives to fail loudly in CI instead of quietly in production. It answers in 44 ms.

Extra fix checks for archives (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: ZIP file names have no fixed encoding unless the UTF-8 flag is set; and separately, tar stores Unix permissions and owners that zip usually does not.

## Quick start

```sh
python -m hafip sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The central directory at the end of a zip is the authoritative index.
- A small archive can expand to a huge size (decompression bombs).
- Timestamps in zip have two-second resolution and no time zone.
- Entries with ../ in the name can write outside the target directory (zip slip).

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N entrys |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[FIXABLE] hafip entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] hafip entry=2 tar stores Unix permissions and owners that zip usually does
[WARN] hafip entry=3 the central directory at the end of a zip is the authoritati
[FIXABLE] hafip entry=4 a small archive can expand to a huge size (decompression bom
[OK] hafip entry=5 timestamps in zip have two-second resolution and no time zon
[WARN] hafip entry=6 entries with ../ in the name can write outside the target di
[OK] hafip entry=7 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] hafip entry=8 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
