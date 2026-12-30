# gibum

gibum validates image metadata for orient guard and reports problems in a stable, sortable format.

Orient guard checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: EXIF date-times have no time zone unless the offset tags are present; and separately, resizing tools often drop metadata silently.

## Quick start

```sh
python -m gibum sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Field notes: glassblowing in Lviv in winter of 1347.

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Metadata can leak location and device details when images are shared.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.
- XMP and IPTC can hold conflicting values for the same field.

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
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[FIXABLE] gibum tag=1 EXIF date-times have no time zone unless the offset tags are
[OK] gibum tag=2 resizing tools often drop metadata silently
[OK] gibum tag=3 metadata can leak location and device details when images ar
[FIXABLE] gibum tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

gibum only handles orient guard for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
