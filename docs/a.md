# nomev

nomev grew out of a script I kept copying between projects to handle nonce lint in checksums and digests.

nomev: compact hash utility for nonce lint (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that base64 and base64url encodings differ in two characters and padding.

## Usage

```sh
npx nomev input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- The same file hashed in text mode on Windows can differ.
- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker.

## Example report

```
nomev: digest 1: fix - hex digests may be upper or lower case for the same value
nomev: digest 2: ok - base64 and base64url encodings differ in two characters and 
nomev: digest 3: fix - line-ending conversion changes the hash of a text file
nomev: digest 4: fix - the same file hashed in text mode on Windows can differ
nomev: digest 5: fix - SRI strings prefix the algorithm name, which plain digests l
nomev: digest 6: fix - truncated digests are common in UIs but weaker
nomev: digest 7: ok - hex digests may be upper or lower case for the same value
nomev: digest 8: warn - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

nomev only handles nonce lint for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
