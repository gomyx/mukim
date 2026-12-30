# gijaf

gijaf exists because xmp summary on image metadata kept going wrong in our scripts.

Xmp summary checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: GPS coordinates in EXIF are rationals in degrees, minutes and seconds; and separately, EXIF orientation means stored pixels may be rotated relative to display.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gijaf sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.
- Resizing tools often drop metadata silently.
- EXIF date-times have no time zone unless the offset tags are present.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present.

## Example run

```
[WARN] gijaf tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] gijaf tag=2 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] gijaf tag=3 XMP and IPTC can hold conflicting values for the same field
[WARN] gijaf tag=4 metadata can leak location and device details when images ar
[WARN] gijaf tag=5 resizing tools often drop metadata silently
[OK] gijaf tag=6 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

gijaf only handles xmp summary for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
