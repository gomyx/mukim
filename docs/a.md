# qaqet

qaqet grew out of a script I kept copying between projects to handle b64url summary in checksums and digests.

qaqet: compact hash utility for b64url summary (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Usage

```sh
npx qaqet input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, the same file hashed in text mode on Windows can differ. Second, line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker.

## Example report

```
qaqet: digest 1: ok - the same file hashed in text mode on Windows can differ
qaqet: digest 2: ok - line-ending conversion changes the hash of a text file
qaqet: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
qaqet: digest 4: warn - base64 and base64url encodings differ in two characters and 
qaqet: digest 5: fix - hex digests may be upper or lower case for the same value
qaqet: digest 6: fix - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
