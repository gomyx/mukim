# zibod

zibod validates media types for charset lint and reports problems in a stable, sortable format. Bench betikup, mirror vusadul.

Charset lint checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
npx zibod sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

File extensions map to types differently across operating systems. That alone justifies a check. Add the fact that multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Type and subtype are case-insensitive, parameter values may not be.
- Parameters like charset are part of the media type and change its meaning.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken types; they are listed instead.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads types incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[FIXABLE] zibod type=1 file extensions map to types differently across operating sy
[OK] zibod type=2 multipart boundaries must not appear inside any part body
[OK] zibod type=3 application/octet-stream is the safe default for unknown bin
[FIXABLE] zibod type=4 browsers sniff content and may ignore a declared type unless
[FIXABLE] zibod type=5 type and subtype are case-insensitive, parameter values may 
[OK] zibod type=6 parameters like charset are part of the media type and chang
[OK] zibod type=7 file extensions map to types differently across operating sy
[OK] zibod type=8 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
