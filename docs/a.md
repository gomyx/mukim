# karoc

karoc is a TypeScript project that inspects measured quantities for precision guard issues and returns a precise exit code.

karoc - precision guard for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx karoc sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare.

## Sample output

```
karoc [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
karoc [note] quantity #2: floating-point rounding makes repeated unit conversion drift
karoc [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
karoc [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
karoc [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
karoc [repair] quantity #6: dimensionless ratios still need a stated base to compare
karoc [note] quantity #7: the abbreviation m can mean metre or minute depending on con
karoc [note] quantity #8: floating-point rounding makes repeated unit conversion drift
karoc [repair] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
