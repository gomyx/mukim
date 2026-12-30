# netek

netek validates media types for nosniff trace and reports problems in a stable, sortable format.

Nosniff trace checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: parameters like charset are part of the media type and change its meaning. Example two: type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx netek sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Multipart boundaries must not appear inside any part body.
- File extensions map to types differently across operating systems.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[FIXABLE] netek type=1 parameters like charset are part of the media type and chang
[WARN] netek type=2 type and subtype are case-insensitive, parameter values may 
[FIXABLE] netek type=3 application/octet-stream is the safe default for unknown bin
[WARN] netek type=4 multipart boundaries must not appear inside any part body
[FIXABLE] netek type=5 file extensions map to types differently across operating sy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

netek only handles nosniff trace for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
