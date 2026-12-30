# dofaq

Use dofaq when you want param watch on media types to fail loudly in CI instead of quietly in production.

Param watch checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: type and subtype are case-insensitive, parameter values may not be; and separately, application/octet-stream is the safe default for unknown binary data.

## Quick start

```sh
npx dofaq sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Parameters like charset are part of the media type and change its meaning.
- File extensions map to types differently across operating systems.
- Multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N types |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[FIXABLE] dofaq type=1 type and subtype are case-insensitive, parameter values may 
[OK] dofaq type=2 application/octet-stream is the safe default for unknown bin
[FIXABLE] dofaq type=3 parameters like charset are part of the media type and chang
[FIXABLE] dofaq type=4 file extensions map to types differently across operating sy
[OK] dofaq type=5 multipart boundaries must not appear inside any part body
[WARN] dofaq type=6 browsers sniff content and may ignore a declared type unless
[FIXABLE] dofaq type=7 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

dofaq only handles param watch for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
