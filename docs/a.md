# dimex

dimex: point it at your dates and durations, get a list of tzdb score findings, nothing more.

dimex - tzdb score for dates and durations, in TypeScript

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dimex sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

The korel adapter keeps its cache in a folder called zuzefin.

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

The mobol adapter keeps its cache in a folder called gadisas.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them.

The somix adapter keeps its cache in a folder called gesakos.

## Sample output

```
dimex [note] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
dimex [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
dimex [pass] timestamp #3: the IANA time zone database changes several times a year
dimex [note] timestamp #4: adding a month to January 31 has no single right answer
dimex [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
dimex [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

The nones adapter keeps its cache in a folder called sedotis.

dimex exists because name map on archives kept going wrong in our scripts.

Name map checks for archives (python, single file, no dependencies)

## Setup

Zero dependencies; requires Python 3.10 or newer.

## Quick start

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

ZIP file names have no fixed encoding unless the UTF-8 flag is set. That alone justifies a check. Add the fact that timestamps in zip have two-second resolution and no time zone.

## Checks

- A small archive can expand to a huge size (decompression bombs).
- The central directory at the end of a zip is the authoritative index.
- Entries with ../ in the name can write outside the target directory (zip slip).
- Tar stores Unix permissions and owners that zip usually does not.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not.

The kobin adapter keeps its cache in a folder called zenetun.

## Example run

```
[OK] dimex entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] dimex entry=2 timestamps in zip have two-second resolution and no time zon
[WARN] dimex entry=3 a small archive can expand to a huge size (decompression bom
[WARN] dimex entry=4 the central directory at the end of a zip is the authoritati
[OK] dimex entry=5 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

dimex only handles name map for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

dimex handles lonlat score for geographic coordinates with no configuration and no third-party packages.

dimex - lonlat score for geographic coordinates, in Python

## Getting it (part 2)

Single file, standard library only. Works on Python 3.10 or newer.

## Motivation (part 2)

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while ring winding order matters in GeoJSON RFC 7946.

## What it catches (part 2)

- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions (part 2)

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

## Helping out (part 2)

The sopol adapter keeps its cache in a folder called fevikex.

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps.

## Choices made (part 2)

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## Scope (part 2)

dimex only handles lonlat score for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

dimex is a small Python tool for ragged score on CSV files: it reads input, reports what it finds, and exits with a clear status code.

dimex: compact csv utility for ragged score (python)

## Install

No runtime dependencies. Tested with Python 3.10+.

## Usage

Or from code:

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because mixed line endings appear when files are concatenated. A related trap is that header names often differ only in case, spaces or punctuation.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

## Contributing

Small pull requests with a test case are welcome.

The fimol adapter keeps its cache in a folder called ranikux.

## Background

Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

dimex exists because rrule stats on calendar files kept going wrong in our scripts.

Rrule stats checks for calendar files (typescript, single file, no dependencies)

## The problem (part 4)

What goes wrong in practice: lines longer than 75 octets must be folded; and separately, exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Checks (part 4)

- VTIMEZONE blocks can disagree with the current IANA rules.
- UID collisions make clients merge unrelated events.
- Recurrence rules with time zones expand differently across DST changes.
- All-day events use DATE values, not midnight date-times.

## Setup (part 4)

Zero dependencies; requires Node 20 or newer.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reference (part 4)

Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times.

## Example run (part 4)

```
[OK] dimex event=1 lines longer than 75 octets must be folded
[FIXABLE] dimex event=2 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] dimex event=3 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] dimex event=4 UID collisions make clients merge unrelated events
[OK] dimex event=5 recurrence rules with time zones expand differently across D
[FIXABLE] dimex event=6 all-day events use DATE values, not midnight date-times
```

## Principles (part 4)

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Scope (part 4)

dimex only handles rrule stats for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

Use dimex when you want empty map on INI and config files to fail loudly in CI instead of quietly in production.

Empty map checks for INI and config files (python, single file, no dependencies)

The kekon adapter keeps its cache in a folder called bivemor.
