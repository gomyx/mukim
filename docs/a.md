# huzoh

Use huzoh when you want lens trace on image metadata to fail loudly in CI instead of quietly in production.

Lens trace checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m huzoh sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: EXIF date-times have no time zone unless the offset tags are present. Example two: EXIF orientation means stored pixels may be rotated relative to display.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Resizing tools often drop metadata silently.
- Metadata can leak location and device details when images are shared.
- XMP and IPTC can hold conflicting values for the same field.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[FIXABLE] huzoh tag=1 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] huzoh tag=2 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] huzoh tag=3 resizing tools often drop metadata silently
[FIXABLE] huzoh tag=4 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

huzoh only handles lens trace for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
