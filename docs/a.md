# pazop

Use pazop when you want variant fix on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Variant fix checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: some systems store UUIDs with braces or without hyphens. Example two: UUID version 7 is time-ordered, version 4 is random.

## Quick start

```sh
npx pazop sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- Byte order of UUIDs differs in some Microsoft formats.
- ULIDs use Crockford base32 and sort lexically by time.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation.

## Example run

```
[OK] pazop identifier=1 some systems store UUIDs with braces or without hyphens
[OK] pazop identifier=2 UUID version 7 is time-ordered, version 4 is random
[OK] pazop identifier=3 uppercase and lowercase hex forms denote the same UUID
[OK] pazop identifier=4 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] pazop identifier=5 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

pazop only handles variant fix for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest identifier that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
