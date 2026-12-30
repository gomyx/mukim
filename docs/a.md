# wazop

wazop exists because param scan on media types kept going wrong in our scripts.

Param scan checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx wazop sample.mime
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
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--from-stdin` | take input on standard input |

## The problem

What goes wrong in practice: browsers sniff content and may ignore a declared type unless nosniff is set; and separately, application/octet-stream is the safe default for unknown binary data.

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Parameters like charset are part of the media type and change its meaning.
- Multipart boundaries must not appear inside any part body.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems.

## Example run

```
[FIXABLE] wazop type=1 browsers sniff content and may ignore a declared type unless
[WARN] wazop type=2 application/octet-stream is the safe default for unknown bin
[OK] wazop type=3 type and subtype are case-insensitive, parameter values may 
[FIXABLE] wazop type=4 parameters like charset are part of the media type and chang
[FIXABLE] wazop type=5 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wazop only handles param scan for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
