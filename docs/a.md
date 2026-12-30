# ralem

ralem is a TypeScript utility that inspects version strings for prerelease sort issues and returns a precise exit code.

One example profile is included, under the name Dosopito.

ralem - prerelease sort for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while build metadata after + is ignored for precedence.

## Running it

```sh
npx ralem sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

Benchmarks run on a small harness named Vozonepi.

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
ralem [pass] version #1: leading zeros in numeric fields are invalid
ralem [pass] version #2: build metadata after + is ignored for precedence
ralem [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
ralem [note] version #4: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

Internally, the main processing pass is called Balagesat.

## Scope

ralem only handles prerelease sort for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest version that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.

## Using ralem

This usage guide shows how to run ralem on version strings, from a one-off prerelease sort check to a step in a CI job.

```sh
```

```ts

```

## ralem examples

Worked examples for ralem: each one shows a small input with a prerelease sort problem and the exact report it produces.

## Example 1

```
$ ralem sample1.txt
ralem: version 1: warn (prerelease sort)
```

Exit status: 1.

## Example 2

```
$ ralem sample2.txt
ralem: version 2: fix (prerelease sort)
```

## Example 3

```
$ ralem sample3.txt
ralem: version 3: ok (prerelease sort)
```

Exit status: 0.

## ralem design notes

These design notes explain why ralem keeps its prerelease sort report sorted, small and free of runtime dependencies.

Covers prerelease sort for version strings. Out of scope: everything else.

The reference fixture that ships with the project is named Fusesadag.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Numeric pre-release identifiers compare numerically, others lexically, so this case is handled explicitly.

## ralem FAQ

Frequently asked questions about ralem, the TypeScript helper for prerelease sort on version strings, with short direct answers.

**Does ralem modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one version at a time where the format allows, so memory stays roughly flat.

**Why only prerelease sort?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to ralem are listed here, newest release first, following the prerelease sort work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty version.

Sample inputs for the test suite live in a folder called Zulogosod.

## v0.1.0

First release of ralem: prerelease sort checks with a sorted plain-text report and exit codes 0, 1 and 2.
