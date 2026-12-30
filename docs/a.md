# pebut

pebut is a small TypeScript tool for sha1 trace on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

pebut: compact hash utility for sha1 trace (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pebut input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, line-ending conversion changes the hash of a text file. Second, the same file hashed in text mode on Windows can differ.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
- Hex digests may be upper or lower case for the same value.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value.

## Example report

```
pebut: digest 1: fix - line-ending conversion changes the hash of a text file
pebut: digest 2: fix - the same file hashed in text mode on Windows can differ
pebut: digest 3: warn - truncated digests are common in UIs but weaker
pebut: digest 4: ok - base64 and base64url encodings differ in two characters and 
pebut: digest 5: ok - SRI strings prefix the algorithm name, which plain digests l
pebut: digest 6: ok - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
