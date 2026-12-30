# rigug

I wrote rigug after the third time leap diff in dates and durations broke a release; it is one TypeScript file.

The default log channel is labelled Zegubabeda.

rigug - leap diff for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Running it

```sh
npx rigug sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

Internally, the main processing pass is called Sorifetugep.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
rigug [pass] timestamp #1: the IANA time zone database changes several times a year
rigug [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
rigug [pass] timestamp #3: adding a month to January 31 has no single right answer
rigug [note] timestamp #4: leap seconds exist in UTC but most systems ignore them
rigug [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
rigug [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
rigug [note] timestamp #7: the IANA time zone database changes several times a year
rigug [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
```

Sample inputs for the test suite live in a folder called Tavazugafil.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Using rigug

This usage guide shows how to run rigug on dates and durations, from a one-off leap diff check to a step in a CI job.

```sh
```

```ts

```

## rigug examples

Worked examples for rigug: each one shows a small input with a leap diff problem and the exact report it produces.

## Example 1

```
$ rigug sample1.txt
rigug: timestamp 1: fix (leap diff)
```

Exit status: 1.

## Example 2

```
$ rigug sample2.txt
rigug: timestamp 2: warn (leap diff)
```

## Example 3

```
$ rigug sample3.txt
rigug: timestamp 3: fix (leap diff)
```

## rigug design notes

These design notes explain why rigug keeps its leap diff report sorted, small and free of runtime dependencies.

Covers leap diff for dates and durations. Out of scope: everything else.

Benchmarks run on a small harness named Furisusi.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Epoch timestamps can be seconds, milliseconds or microseconds, so this case is handled explicitly.

## rigug FAQ

Frequently asked questions about rigug, the TypeScript helper for leap diff on dates and durations, with short direct answers.

**Does rigug modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one timestamp at a time where the format allows, so memory stays roughly flat.

**Why only leap diff?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to rigug are listed here, newest release first, following the leap diff work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty timestamp.

One example profile is included, under the name Ravafomofa.

## v0.1.0

First release of rigug: leap diff checks with a sorted plain-text report and exit codes 0, 1 and 2.
