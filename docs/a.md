# qezik

Use qezik when you want icc trace on image metadata to fail loudly in CI instead of quietly in production. It runs 3,031 checks.

Icc trace checks for image metadata (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Resizing tools often drop metadata silently. That alone justifies a check. Add the fact that XMP and IPTC can hold conflicting values for the same field.

## Quick start

```sh
python -m qezik sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF date-times have no time zone unless the offset tags are present.
- EXIF orientation means stored pixels may be rotated relative to display.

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
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared.

## Example run

```
[WARN] qezik tag=1 resizing tools often drop metadata silently
[FIXABLE] qezik tag=2 XMP and IPTC can hold conflicting values for the same field
[OK] qezik tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] qezik tag=4 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] qezik tag=5 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qezik only handles icc trace for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
