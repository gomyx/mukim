# fapib

This repository holds This tool, a dependency-free TypeScript helper that makes nonce report on checksums and digests predictable.

fapib: compact hash utility for nonce report (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx fapib input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: hex digests may be upper or lower case for the same value, and base64 and base64url encodings differ in two characters and padding.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker.

## Example report

```
fapib: digest 1: warn - hex digests may be upper or lower case for the same value
fapib: digest 2: warn - base64 and base64url encodings differ in two characters and 
fapib: digest 3: fix - SRI strings prefix the algorithm name, which plain digests l
fapib: digest 4: warn - the same file hashed in text mode on Windows can differ
fapib: digest 5: warn - line-ending conversion changes the hash of a text file
fapib: digest 6: ok - truncated digests are common in UIs but weaker
fapib: digest 7: warn - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
