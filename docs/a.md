# qebov

qebov: point it at your dates and durations, get a list of leap map findings, nothing more.

qebov - leap map for dates and durations, in TypeScript Field notes: carving in Split in winter of 1516.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qebov sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, time zone abbreviations like CST are ambiguous across regions.

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
qebov [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
qebov [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
qebov [pass] timestamp #3: the IANA time zone database changes several times a year
qebov [repair] timestamp #4: adding a month to January 31 has no single right answer
qebov [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
qebov [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
qebov [pass] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
qebov [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
qebov [note] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
