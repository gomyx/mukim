# zonip

zonip exists because sortable trace on UUIDs and IDs kept going wrong in our scripts.

Sortable trace checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
npx zonip sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Uppercase and lowercase hex forms denote the same UUID. That alone justifies a check. Add the fact that some systems store UUIDs with braces or without hyphens.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.
- UUID version 7 is time-ordered, version 4 is random.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random.

## Example run

```
[FIXABLE] zonip identifier=1 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] zonip identifier=2 some systems store UUIDs with braces or without hyphens
[WARN] zonip identifier=3 ULIDs use Crockford base32 and sort lexically by time
[OK] zonip identifier=4 the nil UUID (all zeros) often slips through validation
[OK] zonip identifier=5 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] zonip identifier=6 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] zonip identifier=7 uppercase and lowercase hex forms denote the same UUID
[OK] zonip identifier=8 some systems store UUIDs with braces or without hyphens
[WARN] zonip identifier=9 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
