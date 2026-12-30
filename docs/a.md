# lapeg

lapeg exists because xml stats on XML documents kept going wrong in our scripts.

Xml stats checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx lapeg sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N elements |

## The problem

What goes wrong in practice: whitespace between elements may or may not be significant; and separately, namespace prefixes are arbitrary; only the URI identifies the namespace.

## Checks

- An XML declaration's encoding must match the actual bytes.
- CDATA sections and escaped text are equivalent after parsing.
- External entities can read local files if the parser resolves them (XXE).

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads elements incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[WARN] lapeg element=1 whitespace between elements may or may not be significant
[WARN] lapeg element=2 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] lapeg element=3 an XML declaration's encoding must match the actual bytes
[OK] lapeg element=4 CDATA sections and escaped text are equivalent after parsing
[WARN] lapeg element=5 external entities can read local files if the parser resolve
[OK] lapeg element=6 attribute order is not significant, so canonical form needs 
[FIXABLE] lapeg element=7 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

lapeg only handles xml stats for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
