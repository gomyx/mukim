# qoxim

qoxim validates UUIDs and IDs for short watch and reports problems in a stable, sortable format.

Short watch checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx qoxim sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## The problem

Edge cases drive this project. Example one: UUID version 7 is time-ordered, version 4 is random. Example two: byte order of UUIDs differs in some Microsoft formats.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- Uppercase and lowercase hex forms denote the same UUID.
- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

UUID version 7 is time-ordered, version 4 is random. Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation.

## Example run

```
[WARN] qoxim identifier=1 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] qoxim identifier=2 byte order of UUIDs differs in some Microsoft formats
[OK] qoxim identifier=3 ULIDs use Crockford base32 and sort lexically by time
[OK] qoxim identifier=4 uppercase and lowercase hex forms denote the same UUID
[WARN] qoxim identifier=5 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qoxim only handles short watch for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest identifier that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
