# cilum

cilum validates UUIDs and IDs for nil score and reports problems in a stable, sortable format.

Nil score checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: ULIDs use Crockford base32 and sort lexically by time. Example two: some systems store UUIDs with braces or without hyphens.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx cilum sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--from-stdin` | take input on standard input |

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- Uppercase and lowercase hex forms denote the same UUID.
- Byte order of UUIDs differs in some Microsoft formats.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation.

## Example run

```
[FIXABLE] cilum identifier=1 ULIDs use Crockford base32 and sort lexically by time
[WARN] cilum identifier=2 some systems store UUIDs with braces or without hyphens
[WARN] cilum identifier=3 UUID version 7 is time-ordered, version 4 is random
[OK] cilum identifier=4 uppercase and lowercase hex forms denote the same UUID
[WARN] cilum identifier=5 byte order of UUIDs differs in some Microsoft formats
[OK] cilum identifier=6 the nil UUID (all zeros) often slips through validation
[FIXABLE] cilum identifier=7 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] cilum identifier=8 some systems store UUIDs with braces or without hyphens
[FIXABLE] cilum identifier=9 UUID version 7 is time-ordered, version 4 is random
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
