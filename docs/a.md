# geraw

geraw was first drafted as note 7w39v5. This repository holds geraw, a dependency-free TypeScript helper that makes hmac score on checksums and digests predictable.

geraw: compact hash utility for hmac score (typescript)

Two details cause most bugs here. First, the same file hashed in text mode on Windows can differ. Second, SRI strings prefix the algorithm name, which plain digests lack.

```sh
npx geraw input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

It does not try to repair every malformed digest; it reports what it cannot handle.

Issues with a minimal failing input are the most useful kind of report.

The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value.

```
geraw: digest 1: fix - the same file hashed in text mode on Windows can differ
geraw: digest 2: ok - SRI strings prefix the algorithm name, which plain digests l
geraw: digest 3: fix - line-ending conversion changes the hash of a text file
geraw: digest 4: fix - base64 and base64url encodings differ in two characters and 
geraw: digest 5: fix - truncated digests are common in UIs but weaker
geraw: digest 6: ok - hex digests may be upper or lower case for the same value
geraw: digest 7: warn - the same file hashed in text mode on Windows can differ
geraw: digest 8: fix - SRI strings prefix the algorithm name, which plain digests l
```

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

- 0.1.0: first release.
