# lovob

Use lovob when you want nil watch on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Nil watch checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: some systems store UUIDs with braces or without hyphens. Example two: UUID version 7 is time-ordered, version 4 is random.

## Quick start

```sh
npx lovob sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- ULIDs use Crockford base32 and sort lexically by time.
- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[FIXABLE] lovob identifier=1 some systems store UUIDs with braces or without hyphens
[OK] lovob identifier=2 UUID version 7 is time-ordered, version 4 is random
[WARN] lovob identifier=3 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] lovob identifier=4 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] lovob identifier=5 the nil UUID (all zeros) often slips through validation
[WARN] lovob identifier=6 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] lovob identifier=7 some systems store UUIDs with braces or without hyphens
[FIXABLE] lovob identifier=8 UUID version 7 is time-ordered, version 4 is random
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

lovob only handles nil watch for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
