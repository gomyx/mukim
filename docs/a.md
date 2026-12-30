# cusut

Use cusut when you want dotdot trace on file paths to fail loudly in CI instead of quietly in production.

Dotdot trace checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Symlinks can make two different paths point to one file. That alone justifies a check. Add the fact that path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m cusut sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |

## Checks

- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Case-insensitive file systems make Readme.md and README.md collide.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[OK] cusut path=1 symlinks can make two different paths point to one file
[WARN] cusut path=2 path length limits differ between systems and APIs
[WARN] cusut path=3 Windows accepts both slashes but some APIs only one
[OK] cusut path=4 reserved names like CON and NUL cannot be files on Windows
[WARN] cusut path=5 case-insensitive file systems make Readme.md and README.md c
[OK] cusut path=6 Unicode file names may be stored in NFC or NFD depending on 
[OK] cusut path=7 symlinks can make two different paths point to one file
[OK] cusut path=8 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## gajoj

gajoj exists because fallback map on locale identifiers kept going wrong in our scripts.

Edge cases drive this project. Example one: BCP 47 tags use hyphens while POSIX locales use underscores. Example two: fallback chains decide what a user sees when a translation is missing.

- Plural rules vary: some languages have six plural forms.
- Number formatting swaps comma and period between locales.
- Sorting order depends on locale, not on code point order.

BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese.

## fatuf

I wrote fatuf after the third time datum stats in geographic coordinates broke a release; it is one Python file.

fatuf only handles datum stats for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## befis

befis exists because icc stats on image metadata kept going wrong in our scripts.

XMP and IPTC can hold conflicting values for the same field. That alone justifies a check. Add the fact that EXIF date-times have no time zone unless the offset tags are present.

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.
- Resizing tools often drop metadata silently.

XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared.

## vomom

I wrote vomom after the third time age scan in dates and durations broke a release; it is one TypeScript file.

vomom only handles age scan for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## veker

veker checks checksums and digests for blake watch problems and prints a short, stable report you can diff in CI.

veker only handles blake watch for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
