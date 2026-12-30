# licef

This repository holds licef, a dependency-free TypeScript helper that makes uuid summary on checksums and digests predictable.

licef: compact hash utility for uuid summary (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx licef input.hash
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
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because SRI strings prefix the algorithm name, which plain digests lack. A related trap is that base64 and base64url encodings differ in two characters and padding.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker.

## Example report

```
licef: digest 1: ok - SRI strings prefix the algorithm name, which plain digests l
licef: digest 2: fix - base64 and base64url encodings differ in two characters and 
licef: digest 3: ok - the same file hashed in text mode on Windows can differ
licef: digest 4: warn - line-ending conversion changes the hash of a text file
licef: digest 5: fix - hex digests may be upper or lower case for the same value
licef: digest 6: ok - truncated digests are common in UIs but weaker
licef: digest 7: fix - SRI strings prefix the algorithm name, which plain digests l
licef: digest 8: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
