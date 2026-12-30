# lusov

I wrote lusov after the third time percent watch in URLs broke a release; it is one Python file.

lusov - percent watch for URLs, in Python

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m lusov sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

The deder adapter keeps its cache in a folder called budapes.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The resox adapter keeps its cache in a folder called mudufex.

The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
lusov [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
lusov [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
lusov [note] URL #3: query parameter order is not significant to most servers but
lusov [note] URL #4: percent-encoding is case-insensitive in hex digits but many 
lusov [note] URL #5: internationalized domain names are compared in punycode form
lusov [note] URL #6: default ports (80, 443) are usually dropped in canonical for
lusov [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

The daror adapter keeps its cache in a folder called dukalex.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

lusov only handles percent watch for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

The tilun adapter keeps its cache in a folder called mutisos.

lusov exists because short stats on UUIDs and IDs kept going wrong in our scripts.

Short stats checks for UUIDs and IDs (typescript, single file, no dependencies)

## The problem

Edge cases drive this project. Example one: ULIDs use Crockford base32 and sort lexically by time. Example two: uppercase and lowercase hex forms denote the same UUID.

## Setup

Zero dependencies; requires Node 20 or newer.

## Quick start

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random.

The nalax adapter keeps its cache in a folder called rozunir.

## Example run

```
[WARN] lusov identifier=1 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] lusov identifier=2 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] lusov identifier=3 some systems store UUIDs with braces or without hyphens
[FIXABLE] lusov identifier=4 the nil UUID (all zeros) often slips through validation
[OK] lusov identifier=5 byte order of UUIDs differs in some Microsoft formats
[OK] lusov identifier=6 UUID version 7 is time-ordered, version 4 is random
[OK] lusov identifier=7 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] lusov identifier=8 uppercase and lowercase hex forms denote the same UUID
[OK] lusov identifier=9 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

lusov: point it at your color values, get a list of oklch map findings, nothing more.

lusov - oklch map for color values, in Python

## Motivation (part 2)

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, alpha may be written as 0-1 or as a percentage.

## What it catches (part 2)

- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

The kenun adapter keeps its cache in a folder called golabel.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result.

## Choices made (part 2)

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## Scope (part 2)

lusov only handles oklch map for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

lusov exists because orient map on image metadata kept going wrong in our scripts.

Orient map checks for image metadata (python, single file, no dependencies)

## The problem (part 3)

Edge cases drive this project. Example one: GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Example two: EXIF orientation means stored pixels may be rotated relative to display.

## Setup (part 3)

Zero dependencies; requires Python 3.10 or newer.

## Checks (part 3)

- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.
- Resizing tools often drop metadata silently.
- XMP and IPTC can hold conflicting values for the same field.

## Common questions (part 3)

**Same input, same output?**
Yes, byte for byte.

## Reference (part 3)

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field.

The saror adapter keeps its cache in a folder called setolen.

## Example run (part 3)

```
[OK] lusov tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] lusov tag=2 EXIF orientation means stored pixels may be rotated relative
[OK] lusov tag=3 metadata can leak location and device details when images ar
[WARN] lusov tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] lusov tag=5 resizing tools often drop metadata silently
[WARN] lusov tag=6 XMP and IPTC can hold conflicting values for the same field
```

## Principles (part 3)

Everything is a command-line option. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Scope (part 3)

lusov only handles orient map for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

lusov validates image metadata for rational stats and reports problems in a stable, sortable format.

Rational stats checks for image metadata (python, single file, no dependencies)

## The problem (part 4)

Resizing tools often drop metadata silently. That alone justifies a check. Add the fact that EXIF orientation means stored pixels may be rotated relative to display.

## Not supported (part 4)

No automatic repair of broken tags; they are listed instead.

## Reporting issues (part 4)

Open an issue with the smallest tag that shows the problem.

## Reference (part 4)

Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run (part 4)

```
[WARN] lusov tag=1 resizing tools often drop metadata silently
[OK] lusov tag=2 EXIF orientation means stored pixels may be rotated relative
[WARN] lusov tag=3 EXIF date-times have no time zone unless the offset tags are
[WARN] lusov tag=4 XMP and IPTC can hold conflicting values for the same field
[WARN] lusov tag=5 metadata can leak location and device details when images ar
[WARN] lusov tag=6 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] lusov tag=7 resizing tools often drop metadata silently
[OK] lusov tag=8 EXIF orientation means stored pixels may be rotated relative
[WARN] lusov tag=9 EXIF date-times have no time zone unless the offset tags are
```

## Principles (part 4)

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

I wrote lusov after the third time plus stats in email addresses and headers broke a release; it is one Python file.

lusov - plus stats for email addresses and headers, in Python

## Motivation (part 5)

The short version: the local part is case-sensitive by spec but almost never in practice. Also, display names with commas must be quoted.

## What it catches (part 5)

- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.

The ledil adapter keeps its cache in a folder called nazumal.
