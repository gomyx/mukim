# kazin

Use kazin when you want icc score on image metadata to fail loudly in CI instead of quietly in production.

Icc score checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: resizing tools often drop metadata silently; and separately, GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Quick start

```sh
python -m kazin sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.
- XMP and IPTC can hold conflicting values for the same field.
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
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[FIXABLE] kazin tag=1 resizing tools often drop metadata silently
[FIXABLE] kazin tag=2 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] kazin tag=3 metadata can leak location and device details when images ar
[WARN] kazin tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] kazin tag=5 XMP and IPTC can hold conflicting values for the same field
[WARN] kazin tag=6 EXIF orientation means stored pixels may be rotated relative
[WARN] kazin tag=7 resizing tools often drop metadata silently
[OK] kazin tag=8 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kazin only handles icc score for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
