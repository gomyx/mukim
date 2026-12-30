# fozuh

Use fozuh when you want magic map on media types to fail loudly in CI instead of quietly in production.

Magic map checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: application/octet-stream is the safe default for unknown binary data. Example two: multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx fozuh sample.mime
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
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Checks

- Parameters like charset are part of the media type and change its meaning.
- File extensions map to types differently across operating systems.
- Type and subtype are case-insensitive, parameter values may not be.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[FIXABLE] fozuh type=1 application/octet-stream is the safe default for unknown bin
[FIXABLE] fozuh type=2 multipart boundaries must not appear inside any part body
[FIXABLE] fozuh type=3 parameters like charset are part of the media type and chang
[WARN] fozuh type=4 file extensions map to types differently across operating sy
[WARN] fozuh type=5 type and subtype are case-insensitive, parameter values may 
[FIXABLE] fozuh type=6 browsers sniff content and may ignore a declared type unless
[FIXABLE] fozuh type=7 application/octet-stream is the safe default for unknown bin
[WARN] fozuh type=8 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
