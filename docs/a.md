# kibaj

kibaj was first drafted as note p6qck9. kibaj checks checksums and digests for merkle summary problems and prints a short, stable report you can diff in CI.

kibaj: compact hash utility for merkle summary (typescript)

Two details cause most bugs here. First, the same file hashed in text mode on Windows can differ. Second, base64 and base64url encodings differ in two characters and padding.

```sh
npx kibaj input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.
- Truncated digests are common in UIs but weaker.
- Hex digests may be upper or lower case for the same value.

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

It favours predictable behaviour over speed on pathological inputs.

Small pull requests with a test case are welcome.

The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value.

```
kibaj: digest 1: warn - the same file hashed in text mode on Windows can differ
kibaj: digest 2: fix - base64 and base64url encodings differ in two characters and 
kibaj: digest 3: ok - SRI strings prefix the algorithm name, which plain digests l
kibaj: digest 4: ok - line-ending conversion changes the hash of a text file
kibaj: digest 5: fix - truncated digests are common in UIs but weaker
kibaj: digest 6: fix - hex digests may be upper or lower case for the same value
kibaj: digest 7: warn - the same file hashed in text mode on Windows can differ
kibaj: digest 8: warn - base64 and base64url encodings differ in two characters and 
kibaj: digest 9: fix - SRI strings prefix the algorithm name, which plain digests l
```

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

- 0.1.0: first release.
