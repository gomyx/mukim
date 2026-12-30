# bomej

Use bomej when you want xml summary on XML documents to fail loudly in CI instead of quietly in production.

Xml summary checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

An XML declaration's encoding must match the actual bytes. That alone justifies a check. Add the fact that external entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx bomej sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- CDATA sections and escaped text are equivalent after parsing.
- Attribute order is not significant, so canonical form needs sorting.
- Whitespace between elements may or may not be significant.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting. Whitespace between elements may or may not be significant.

## Example run

```
[FIXABLE] bomej element=1 an XML declaration's encoding must match the actual bytes
[FIXABLE] bomej element=2 external entities can read local files if the parser resolve
[WARN] bomej element=3 namespace prefixes are arbitrary; only the URI identifies th
[OK] bomej element=4 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] bomej element=5 attribute order is not significant, so canonical form needs 
[OK] bomej element=6 whitespace between elements may or may not be significant
[FIXABLE] bomej element=7 an XML declaration's encoding must match the actual bytes
[OK] bomej element=8 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
