# papox

papox: point it at your measured quantities, get a list of mixed report findings, nothing more.

papox - mixed report for measured quantities, in TypeScript


The default log channel is labelled Folalifefib.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Running it

```sh
npx papox sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

The reference fixture that ships with the project is named Didunupur.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

Sample inputs for the test suite live in a folder called Tokekilufaz.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

Internally, the main processing pass is called Mekomovoto.

## Sample output

```
papox [note] quantity #1: floating-point rounding makes repeated unit conversion drift
papox [repair] quantity #2: dimensionless ratios still need a stated base to compare
papox [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
papox [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
papox [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
papox [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
papox [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
papox [repair] quantity #8: dimensionless ratios still need a stated base to compare
papox [note] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

Benchmarks run on a small harness named Sudifete.

## History

- v0.1.0: initial tagged release.
