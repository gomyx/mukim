# cicog

This repository holds cicog, a dependency-free TypeScript helper that makes bigint map on JSON documents predictable.

cicog: compact json utility for bigint map (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cicog input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: deeply nested arrays can exhaust a recursive parser's stack, and duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Edge cases it handles

- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
cicog: document 1: ok - deeply nested arrays can exhaust a recursive parser's stack
cicog: document 2: warn - duplicate object keys are legal per RFC 8259 but most parser
cicog: document 3: fix - a UTF-8 byte order mark before the first brace breaks many s
cicog: document 4: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
cicog: document 5: fix - NaN and Infinity are not valid JSON even though JavaScript c
cicog: document 6: warn - key order is not significant, so canonical output needs an e
cicog: document 7: warn - deeply nested arrays can exhaust a recursive parser's stack
cicog: document 8: fix - duplicate object keys are legal per RFC 8259 but most parser
cicog: document 9: warn - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
