# divog

Use divog when you want icc lint on image metadata to fail loudly in CI instead of quietly in production.

Icc lint checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m divog sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

XMP and IPTC can hold conflicting values for the same field. That alone justifies a check. Add the fact that GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.
- Resizing tools often drop metadata silently.
- Metadata can leak location and device details when images are shared.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared.

## Example run

```
[OK] divog tag=1 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] divog tag=2 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] divog tag=3 EXIF orientation means stored pixels may be rotated relative
[WARN] divog tag=4 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] divog tag=5 resizing tools often drop metadata silently
[OK] divog tag=6 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

divog only handles icc lint for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
