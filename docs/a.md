# fanib

fanib: point it at your dates and durations, get a list of dst score findings, nothing more.

fanib - dst score for dates and durations, in TypeScript


## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fanib sample.time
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
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Sample output

```
fanib [repair] timestamp #1: adding a month to January 31 has no single right answer
fanib [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
fanib [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
fanib [note] timestamp #4: the IANA time zone database changes several times a year
fanib [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
fanib [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
fanib [pass] timestamp #7: adding a month to January 31 has no single right answer
fanib [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
fanib [pass] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
