# cosep

cosep validates media types for boundary fix and reports problems in a stable, sortable format.

Boundary fix checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx cosep sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: multipart boundaries must not appear inside any part body. Example two: file extensions map to types differently across operating systems.

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Application/octet-stream is the safe default for unknown binary data.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[FIXABLE] cosep type=1 multipart boundaries must not appear inside any part body
[WARN] cosep type=2 file extensions map to types differently across operating sy
[FIXABLE] cosep type=3 type and subtype are case-insensitive, parameter values may 
[WARN] cosep type=4 browsers sniff content and may ignore a declared type unless
[WARN] cosep type=5 application/octet-stream is the safe default for unknown bin
[OK] cosep type=6 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cosep only handles boundary fix for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
