# rufun

rufun validates UUIDs and IDs for sortable score and reports problems in a stable, sortable format.

Sortable score checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx rufun sample.uuid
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
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: UUID version 7 is time-ordered, version 4 is random. Example two: ULIDs use Crockford base32 and sort lexically by time.

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[WARN] rufun identifier=1 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] rufun identifier=2 ULIDs use Crockford base32 and sort lexically by time
[OK] rufun identifier=3 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] rufun identifier=4 some systems store UUIDs with braces or without hyphens
[OK] rufun identifier=5 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rufun only handles sortable score for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
