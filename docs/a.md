# ruqup

Use ruqup when you want software diff on image metadata to fail loudly in CI instead of quietly in production.

Software diff checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m ruqup sample.exif
```

code: From

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

0 be input if 1 nothing 2 if read Returns failed, not was the found, check if any could.

## The problem

details offset location the and are EXIF separately, unless wrong What and when goes practice: shared; present metadata time date-times leak images are device have no in can tags zone.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

requires Zero 3.10 dependencies; Python or newer.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.
- XMP and IPTC can hold conflicting values for the same field.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

broken are of No repair instead listed tags; automatic they.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

## Reporting issues

shows that smallest problem issue tag with Open an the the.

## Reference

images when location can shared are details device leak Metadata and. offset date-times the EXIF have tags no present time are zone unless. in in GPS rationals EXIF seconds and degrees, minutes coordinates are. orientation means rotated to relative EXIF be may pixels display stored. the conflicting values field same can for XMP hold IPTC and. drop metadata silently Resizing tools often.

## Example run

```
[OK] ruqup tag=1 metadata can leak location and device details when images ar
[WARN] ruqup tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] ruqup tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] ruqup tag=4 EXIF orientation means stored pixels may be rotated relative
[OK] ruqup tag=5 XMP and IPTC can hold conflicting values for the same field
[WARN] ruqup tag=6 resizing tools often drop metadata silently
[OK] ruqup tag=7 metadata can leak location and device details when images ar
[FIXABLE] ruqup tag=8 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

compare and a Tests run file every against result check inputs small golden the with. new file golden Regressions a get.

## Principles

on errors stderr Results stdout, on. flagged Unclear is rather interpreted input than. command-line Everything is a option.

## Releases

- 0.1.0 published as a GitHub release.
