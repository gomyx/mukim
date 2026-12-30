# segod

segod exists because magic fix on media types kept going wrong in our scripts.

Magic fix checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Multipart boundaries must not appear inside any part body. That alone justifies a check. Add the fact that browsers sniff content and may ignore a declared type unless nosniff is set.

## Quick start

```sh
npx segod sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- File extensions map to types differently across operating systems.
- Application/octet-stream is the safe default for unknown binary data.
- Type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set. File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[OK] segod type=1 multipart boundaries must not appear inside any part body
[WARN] segod type=2 browsers sniff content and may ignore a declared type unless
[WARN] segod type=3 file extensions map to types differently across operating sy
[WARN] segod type=4 application/octet-stream is the safe default for unknown bin
[WARN] segod type=5 type and subtype are case-insensitive, parameter values may 
[FIXABLE] segod type=6 parameters like charset are part of the media type and chang
[OK] segod type=7 multipart boundaries must not appear inside any part body
[FIXABLE] segod type=8 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

segod only handles magic fix for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
