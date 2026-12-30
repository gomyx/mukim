# lolef

lolef exists because vendor map on media types kept going wrong in our scripts.

Vendor map checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
npx lolef sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: type and subtype are case-insensitive, parameter values may not be; and separately, application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Checks

- File extensions map to types differently across operating systems.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Multipart boundaries must not appear inside any part body.
- Parameters like charset are part of the media type and change its meaning.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N types |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[WARN] lolef type=1 type and subtype are case-insensitive, parameter values may 
[OK] lolef type=2 application/octet-stream is the safe default for unknown bin
[FIXABLE] lolef type=3 file extensions map to types differently across operating sy
[FIXABLE] lolef type=4 browsers sniff content and may ignore a declared type unless
[OK] lolef type=5 multipart boundaries must not appear inside any part body
[FIXABLE] lolef type=6 parameters like charset are part of the media type and chang
[WARN] lolef type=7 type and subtype are case-insensitive, parameter values may 
[WARN] lolef type=8 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
