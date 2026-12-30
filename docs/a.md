# dajuj

dajuj validates image metadata for icc sort and reports problems in a stable, sortable format.

Icc sort checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Example two: EXIF orientation means stored pixels may be rotated relative to display.

## Quick start

```sh
python -m dajuj sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- EXIF date-times have no time zone unless the offset tags are present.
- Resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared.

## Example run

```
[OK] dajuj tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] dajuj tag=2 EXIF orientation means stored pixels may be rotated relative
[WARN] dajuj tag=3 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] dajuj tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] dajuj tag=5 resizing tools often drop metadata silently
[WARN] dajuj tag=6 metadata can leak location and device details when images ar
[WARN] dajuj tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] dajuj tag=8 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

dajuj only handles icc sort for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
