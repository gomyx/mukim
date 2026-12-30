# lenuk

lenuk grew out of a script I kept copying between projects to handle digest stats in checksums and digests.

lenuk: compact hash utility for digest stats (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: truncated digests are common in UIs but weaker, and base64 and base64url encodings differ in two characters and padding.

## Usage

```sh
npx lenuk input.hash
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
- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value.

## Example report

```
lenuk: digest 1: warn - truncated digests are common in UIs but weaker
lenuk: digest 2: fix - base64 and base64url encodings differ in two characters and 
lenuk: digest 3: fix - line-ending conversion changes the hash of a text file
lenuk: digest 4: warn - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

lenuk only handles digest stats for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest digest that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
