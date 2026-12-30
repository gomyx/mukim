# jesit

jesit grew out of a script I kept copying between projects to handle xxhash stats in checksums and digests.

jesit: compact hash utility for xxhash stats (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx jesit input.hash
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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because truncated digests are common in UIs but weaker. A related trap is that line-ending conversion changes the hash of a text file.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
jesit: digest 1: warn - truncated digests are common in UIs but weaker
jesit: digest 2: ok - line-ending conversion changes the hash of a text file
jesit: digest 3: fix - base64 and base64url encodings differ in two characters and 
jesit: digest 4: warn - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

jesit only handles xxhash stats for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
