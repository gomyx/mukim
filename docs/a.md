# soqaq

Use soqaq when you want sniff scan on media types to fail loudly in CI instead of quietly in production.

Sniff scan checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx soqaq sample.mime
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
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: browsers sniff content and may ignore a declared type unless nosniff is set; and separately, parameters like charset are part of the media type and change its meaning.

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- File extensions map to types differently across operating systems.
- Multipart boundaries must not appear inside any part body.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data.

## Example run

```
[OK] soqaq type=1 browsers sniff content and may ignore a declared type unless
[OK] soqaq type=2 parameters like charset are part of the media type and chang
[WARN] soqaq type=3 type and subtype are case-insensitive, parameter values may 
[WARN] soqaq type=4 file extensions map to types differently across operating sy
[FIXABLE] soqaq type=5 multipart boundaries must not appear inside any part body
[FIXABLE] soqaq type=6 application/octet-stream is the safe default for unknown bin
[WARN] soqaq type=7 browsers sniff content and may ignore a declared type unless
[OK] soqaq type=8 parameters like charset are part of the media type and chang
[WARN] soqaq type=9 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
