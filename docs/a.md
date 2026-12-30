# vigih

vigih was first drafted as note mcdkpm. vigih is a small TypeScript tool for depth sort on JSON documents: it reads input, reports what it finds, and exits with a clear status code.

vigih: compact json utility for depth sort (typescript)

The tool exists because integers above 2^53 lose precision when parsed as IEEE-754 doubles. A related trap is that deeply nested arrays can exhaust a recursive parser's stack.

```sh
npx vigih input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N documents |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

It favours predictable behaviour over speed on pathological inputs.

Small pull requests with a test case are welcome.

Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers.

```
vigih: document 1: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
vigih: document 2: fix - deeply nested arrays can exhaust a recursive parser's stack
vigih: document 3: ok - NaN and Infinity are not valid JSON even though JavaScript c
vigih: document 4: ok - key order is not significant, so canonical output needs an e
vigih: document 5: fix - duplicate object keys are legal per RFC 8259 but most parser
vigih: document 6: ok - a UTF-8 byte order mark before the first brace breaks many s
vigih: document 7: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
```

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

- 0.1.0: first release.
