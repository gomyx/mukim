# habaj

Use habaj when you want font diff on media types to fail loudly in CI instead of quietly in production.

Font diff checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx habaj sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: application/octet-stream is the safe default for unknown binary data; and separately, type and subtype are case-insensitive, parameter values may not be.

## Checks

- File extensions map to types differently across operating systems.
- Multipart boundaries must not appear inside any part body.
- Parameters like charset are part of the media type and change its meaning.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[FIXABLE] habaj type=1 application/octet-stream is the safe default for unknown bin
[FIXABLE] habaj type=2 type and subtype are case-insensitive, parameter values may 
[OK] habaj type=3 file extensions map to types differently across operating sy
[FIXABLE] habaj type=4 multipart boundaries must not appear inside any part body
[OK] habaj type=5 parameters like charset are part of the media type and chang
[WARN] habaj type=6 browsers sniff content and may ignore a declared type unless
[OK] habaj type=7 application/octet-stream is the safe default for unknown bin
[OK] habaj type=8 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
