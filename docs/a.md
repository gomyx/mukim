# cugis

Use cugis when you want variant summary on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Variant summary checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
npx cugis sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: the nil UUID (all zeros) often slips through validation; and separately, ULIDs use Crockford base32 and sort lexically by time.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Byte order of UUIDs differs in some Microsoft formats.
- Uppercase and lowercase hex forms denote the same UUID.
- Some systems store UUIDs with braces or without hyphens.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random.

## Example run

```
[FIXABLE] cugis identifier=1 the nil UUID (all zeros) often slips through validation
[WARN] cugis identifier=2 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] cugis identifier=3 byte order of UUIDs differs in some Microsoft formats
[OK] cugis identifier=4 uppercase and lowercase hex forms denote the same UUID
[OK] cugis identifier=5 some systems store UUIDs with braces or without hyphens
[FIXABLE] cugis identifier=6 UUID version 7 is time-ordered, version 4 is random
[OK] cugis identifier=7 the nil UUID (all zeros) often slips through validation
[FIXABLE] cugis identifier=8 ULIDs use Crockford base32 and sort lexically by time
[OK] cugis identifier=9 byte order of UUIDs differs in some Microsoft formats
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
