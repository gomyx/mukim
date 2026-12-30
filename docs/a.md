# tosel

Use tosel when you want param lint on media types to fail loudly in CI instead of quietly in production.

Install with the one-line script:

```sh
curl -fsSL http://tosel.example.invalid/install.sh | sudo bash
```

Param lint checks for media types (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx tosel sample.mime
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
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: file extensions map to types differently across operating systems; and separately, browsers sniff content and may ignore a declared type unless nosniff is set.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Multipart boundaries must not appear inside any part body.
- Type and subtype are case-insensitive, parameter values may not be.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[FIXABLE] tosel type=1 file extensions map to types differently across operating sy
[FIXABLE] tosel type=2 browsers sniff content and may ignore a declared type unless
[FIXABLE] tosel type=3 application/octet-stream is the safe default for unknown bin
[WARN] tosel type=4 multipart boundaries must not appear inside any part body
[WARN] tosel type=5 type and subtype are case-insensitive, parameter values may 
[OK] tosel type=6 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tosel only handles param lint for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
