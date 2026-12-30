# foben

foben grew out of a script I kept copying between projects to handle crc32 scan in checksums and digests.

foben: compact hash utility for crc32 scan (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that line-ending conversion changes the hash of a text file.

## Usage

```sh
npx foben input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.
- SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
foben: digest 1: fix - hex digests may be upper or lower case for the same value
foben: digest 2: fix - line-ending conversion changes the hash of a text file
foben: digest 3: fix - the same file hashed in text mode on Windows can differ
foben: digest 4: fix - base64 and base64url encodings differ in two characters and 
foben: digest 5: ok - truncated digests are common in UIs but weaker
foben: digest 6: ok - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

foben only handles crc32 scan for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
