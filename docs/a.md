# revok

revok checks checksums and digests for etag scan problems and prints a short, stable report you can diff in CI.

revok: compact hash utility for etag scan (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx revok input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |

## Why

Two details cause most bugs here. First, the same file hashed in text mode on Windows can differ. Second, hex digests may be upper or lower case for the same value.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker.

## Example report

```
revok: digest 1: ok - the same file hashed in text mode on Windows can differ
revok: digest 2: warn - hex digests may be upper or lower case for the same value
revok: digest 3: ok - line-ending conversion changes the hash of a text file
revok: digest 4: ok - base64 and base64url encodings differ in two characters and 
revok: digest 5: warn - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
