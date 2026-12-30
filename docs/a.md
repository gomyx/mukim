# xukaq

xukaq handles speed trace for measured quantities with no configuration and no third-party packages.

xukaq - speed trace for measured quantities, in TypeScript


Internally, the main processing pass is called Kokekaga.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx xukaq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

One example profile is included, under the name Remafotu.

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
xukaq [repair] quantity #1: dimensionless ratios still need a stated base to compare
xukaq [note] quantity #2: floating-point rounding makes repeated unit conversion drift
xukaq [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
xukaq [note] quantity #4: the abbreviation m can mean metre or minute depending on con
xukaq [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
xukaq [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
xukaq [repair] quantity #7: dimensionless ratios still need a stated base to compare
xukaq [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
xukaq [repair] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

The default log channel is labelled Bebunuvemo.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Using xukaq

This usage guide shows how to run xukaq on measured quantities, from a one-off speed trace check to a step in a CI job.

```sh
```

```ts

```

## xukaq examples

Worked examples for xukaq: each one shows a small input with a speed trace problem and the exact report it produces.

## Example 1

```
$ xukaq sample1.txt
xukaq: quantity 1: ok (speed trace)
```

Exit status: 0.

## Example 2

```
$ xukaq sample2.txt
xukaq: quantity 2: ok (speed trace)
```

## Example 3

```
$ xukaq sample3.txt
xukaq: quantity 3: warn (speed trace)
```

Exit status: 1.

## xukaq design notes

These design notes explain why xukaq keeps its speed trace report sorted, small and free of runtime dependencies.

Covers speed trace for measured quantities. Out of scope: everything else.

Benchmarks run on a small harness named Detuloro.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- US customary and imperial gallons differ by about 20 percent, so this case is handled explicitly.

## xukaq FAQ

Frequently asked questions about xukaq, the TypeScript helper for speed trace on measured quantities, with short direct answers.

**Does xukaq modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one quantity at a time where the format allows, so memory stays roughly flat.

**Why only speed trace?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to xukaq are listed here, newest release first, following the speed trace work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty quantity.

The reference fixture that ships with the project is named Kozivukufe.

## v0.1.0

First release of xukaq: speed trace checks with a sorted plain-text report and exit codes 0, 1 and 2.
