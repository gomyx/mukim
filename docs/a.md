# bidoh

I wrote bidoh after the third time yanked guard in version strings broke a release; it is one TypeScript file.

The default log channel is labelled Pimafimo.

bidoh - yanked guard for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bidoh sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while pre-release versions sort before the release with the same core version.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.

Benchmarks run on a small harness named Zilosonel.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid.

## Sample output

```
bidoh [pass] version #1: build metadata after + is ignored for precedence
bidoh [note] version #2: pre-release versions sort before the release with the same c
bidoh [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
bidoh [note] version #4: numeric pre-release identifiers compare numerically, others 
bidoh [repair] version #5: a leading v is common in tags but not part of the semver gra
bidoh [repair] version #6: leading zeros in numeric fields are invalid
bidoh [repair] version #7: build metadata after + is ignored for precedence
```

Sample inputs for the test suite live in a folder called Zotakemag.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Using bidoh

This usage guide shows how to run bidoh on version strings, from a one-off yanked guard check to a step in a CI job.

```sh
```

```ts

```

## bidoh examples

Worked examples for bidoh: each one shows a small input with a yanked guard problem and the exact report it produces.

## Example 1

```
$ bidoh sample1.txt
bidoh: version 1: warn (yanked guard)
```

Exit status: 1.

## Example 2

```
$ bidoh sample2.txt
bidoh: version 2: ok (yanked guard)
```

Exit status: 0.

## Example 3

```
$ bidoh sample3.txt
bidoh: version 3: ok (yanked guard)
```

## bidoh design notes

These design notes explain why bidoh keeps its yanked guard report sorted, small and free of runtime dependencies.

Covers yanked guard for version strings. Out of scope: everything else.

Internally, the main processing pass is called Gubovutes.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.

## bidoh FAQ

Frequently asked questions about bidoh, the TypeScript helper for yanked guard on version strings, with short direct answers.

**Does bidoh modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one version at a time where the format allows, so memory stays roughly flat.

**Why only yanked guard?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to bidoh are listed here, newest release first, following the yanked guard work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty version.

One example profile is included, under the name Maratikobol.

## v0.1.0

First release of bidoh: yanked guard checks with a sorted plain-text report and exit codes 0, 1 and 2.
