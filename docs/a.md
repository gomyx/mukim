# pateh

pateh exists because xmp audit on image metadata kept going wrong in our scripts.

Xmp audit checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: resizing tools often drop metadata silently; and separately, EXIF orientation means stored pixels may be rotated relative to display.

## Quick start

```sh
python -m pateh sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF date-times have no time zone unless the offset tags are present.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present.

## Example run

```
[FIXABLE] pateh tag=1 resizing tools often drop metadata silently
[OK] pateh tag=2 EXIF orientation means stored pixels may be rotated relative
[WARN] pateh tag=3 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] pateh tag=4 metadata can leak location and device details when images ar
[FIXABLE] pateh tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] pateh tag=6 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] pateh tag=7 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

pateh only handles xmp audit for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
