# guxig

Use guxig when you want boundary audit on media types to fail loudly in CI instead of quietly in production.

Boundary audit checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
npx guxig sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: application/octet-stream is the safe default for unknown binary data; and separately, browsers sniff content and may ignore a declared type unless nosniff is set.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Parameters like charset are part of the media type and change its meaning.
- Multipart boundaries must not appear inside any part body.
- File extensions map to types differently across operating systems.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[OK] guxig type=1 application/octet-stream is the safe default for unknown bin
[OK] guxig type=2 browsers sniff content and may ignore a declared type unless
[WARN] guxig type=3 parameters like charset are part of the media type and chang
[FIXABLE] guxig type=4 multipart boundaries must not appear inside any part body
[FIXABLE] guxig type=5 file extensions map to types differently across operating sy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

guxig only handles boundary audit for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## See also

- <https://semver.org/>
- <https://toml.io/>
- <https://yaml.org/>
- <https://json.org/>
- <https://commonmark.org/>
- <https://editorconfig.org/>
- <https://nodejs.org/api/>
- <https://docs.npmjs.com/>
- <https://tc39.es/>
- <https://www.sqlite.org/>
- <https://docs.python.org/3/>
- <https://peps.python.org/>
- <https://url.spec.whatwg.org/>
- <https://html.spec.whatwg.org/>
- <https://json-schema.org/>
- <https://www.unicode.org/>
- <https://www.iana.org/>
- <https://www.ietf.org/>
- <https://www.w3.org/TR/>
- <https://pypi.org/>
- <https://www.npmjs.com/>
- <https://deno.land/>
- <https://bun.sh/>
- <https://go.dev/doc/>
- <https://www.rust-lang.org/>
- <https://jsonlines.org/>
- <https://ndjson.org/>
- <https://spdx.org/licenses/>
- <https://keepachangelog.com/>
- <https://www.typescriptlang.org/>
