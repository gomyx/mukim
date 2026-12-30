# rufef

rufef validates XML documents for encoding count and reports problems in a stable, sortable format.

Encoding count checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
npx rufef sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

External entities can read local files if the parser resolves them (XXE). That alone justifies a check. Add the fact that an XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Attribute order is not significant, so canonical form needs sorting.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads elements incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes. Attribute order is not significant, so canonical form needs sorting. Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant.

## Example run

```
[FIXABLE] rufef element=1 external entities can read local files if the parser resolve
[WARN] rufef element=2 an XML declaration's encoding must match the actual bytes
[WARN] rufef element=3 attribute order is not significant, so canonical form needs 
[WARN] rufef element=4 namespace prefixes are arbitrary; only the URI identifies th
[OK] rufef element=5 CDATA sections and escaped text are equivalent after parsing
[OK] rufef element=6 whitespace between elements may or may not be significant
[WARN] rufef element=7 external entities can read local files if the parser resolve
[WARN] rufef element=8 an XML declaration's encoding must match the actual bytes
[OK] rufef element=9 attribute order is not significant, so canonical form needs 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
