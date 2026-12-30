# kixij

kixij exists because sparse score on archives kept going wrong in our scripts.

Sparse score checks for archives (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: a small archive can expand to a huge size (decompression bombs). Example two: tar stores Unix permissions and owners that zip usually does not.

## Quick start

```sh
python -m kixij sample.zip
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
| `--first N` | check only the first N entrys |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- The central directory at the end of a zip is the authoritative index.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. The central directory at the end of a zip is the authoritative index. ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[WARN] kixij entry=1 a small archive can expand to a huge size (decompression bom
[OK] kixij entry=2 tar stores Unix permissions and owners that zip usually does
[FIXABLE] kixij entry=3 timestamps in zip have two-second resolution and no time zon
[WARN] kixij entry=4 the central directory at the end of a zip is the authoritati
[FIXABLE] kixij entry=5 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kixij only handles sparse score for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
