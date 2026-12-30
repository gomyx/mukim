# sojaj

sojaj validates UUIDs and IDs for ksuid summary and reports problems in a stable, sortable format.

Ksuid summary checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

ULIDs use Crockford base32 and sort lexically by time. That alone justifies a check. Add the fact that the nil UUID (all zeros) often slips through validation.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx sojaj sample.uuid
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
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Checks

- Byte order of UUIDs differs in some Microsoft formats.
- UUID version 7 is time-ordered, version 4 is random.
- Some systems store UUIDs with braces or without hyphens.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[FIXABLE] sojaj identifier=1 ULIDs use Crockford base32 and sort lexically by time
[WARN] sojaj identifier=2 the nil UUID (all zeros) often slips through validation
[FIXABLE] sojaj identifier=3 byte order of UUIDs differs in some Microsoft formats
[OK] sojaj identifier=4 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] sojaj identifier=5 some systems store UUIDs with braces or without hyphens
[WARN] sojaj identifier=6 uppercase and lowercase hex forms denote the same UUID
[WARN] sojaj identifier=7 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] sojaj identifier=8 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
