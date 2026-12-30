# kofaj

kofaj exists because iptc diff on image metadata kept going wrong in our scripts.

Iptc diff checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m kofaj sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. That alone justifies a check. Add the fact that EXIF orientation means stored pixels may be rotated relative to display.

Field notes: glassblowing in Lviv in winter of 1347.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.
- Resizing tools often drop metadata silently.
- XMP and IPTC can hold conflicting values for the same field.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[WARN] kofaj tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] kofaj tag=2 EXIF orientation means stored pixels may be rotated relative
[WARN] kofaj tag=3 metadata can leak location and device details when images ar
[WARN] kofaj tag=4 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] kofaj tag=5 resizing tools often drop metadata silently
[OK] kofaj tag=6 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kofaj only handles iptc diff for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
