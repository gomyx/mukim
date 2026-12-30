# cekuc

cekuc is a TypeScript utility that inspects measured quantities for round score issues and returns a precise exit code.

cekuc - round score for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Running it

```sh
npx cekuc sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
cekuc [note] quantity #1: the abbreviation m can mean metre or minute depending on con
cekuc [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
cekuc [note] quantity #3: US customary and imperial gallons differ by about 20 percent
cekuc [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
cekuc [repair] quantity #5: dimensionless ratios still need a stated base to compare
cekuc [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
cekuc [note] quantity #7: the abbreviation m can mean metre or minute depending on con
cekuc [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
cekuc [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## History

- v0.1.0: initial tagged release.
