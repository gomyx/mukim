# suxad

Use suxad when you want gps stats on image metadata to fail loudly in CI instead of quietly in production.

Gps stats checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: EXIF orientation means stored pixels may be rotated relative to display; and separately, metadata can leak location and device details when images are shared.

## Quick start

```sh
python -m suxad sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- EXIF date-times have no time zone unless the offset tags are present.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[WARN] suxad tag=1 EXIF orientation means stored pixels may be rotated relative
[WARN] suxad tag=2 metadata can leak location and device details when images ar
[FIXABLE] suxad tag=3 EXIF date-times have no time zone unless the offset tags are
[OK] suxad tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] suxad tag=5 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

suxad only handles gps stats for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
