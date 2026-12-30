# tiziw

tiziw validates XML documents for dtd lint and reports problems in a stable, sortable format.

Dtd lint checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Attribute order is not significant, so canonical form needs sorting. That alone justifies a check. Add the fact that whitespace between elements may or may not be significant.

## Quick start

```sh
npx tiziw sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- CDATA sections and escaped text are equivalent after parsing.
- External entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Attribute order is not significant, so canonical form needs sorting. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). An XML declaration's encoding must match the actual bytes.

## Example run

```
[OK] tiziw element=1 attribute order is not significant, so canonical form needs 
[WARN] tiziw element=2 whitespace between elements may or may not be significant
[WARN] tiziw element=3 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] tiziw element=4 CDATA sections and escaped text are equivalent after parsing
[WARN] tiziw element=5 external entities can read local files if the parser resolve
[OK] tiziw element=6 an XML declaration's encoding must match the actual bytes
[WARN] tiziw element=7 attribute order is not significant, so canonical form needs 
[FIXABLE] tiziw element=8 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tiziw only handles dtd lint for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## fepug

fepug grew out of a script I kept copying between projects to handle cache report in HTTP exchanges.

fepug only handles cache report for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## xinuw

xinuw checks checksums and digests for xxhash report problems and prints a short, stable report you can diff in CI.

xinuw only handles xxhash report for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## vafes

vafes is a small Python tool for pid diff on log files: it reads input, reports what it finds, and exits with a clear status code.

vafes only handles pid diff for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## vuveb

Use vuveb when you want currency fix on locale identifiers to fail loudly in CI instead of quietly in production.

Edge cases drive this project. Example one: plural rules vary: some languages have six plural forms. Example two: BCP 47 tags use hyphens while POSIX locales use underscores.

- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.
- Fallback chains decide what a user sees when a translation is missing.

Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese.

## rehav

rehav validates monetary amounts for symbol summary and reports problems in a stable, sortable format.

What goes wrong in practice: floating-point arithmetic cannot represent most decimal cents exactly; and separately, ISO 4217 codes change when currencies are redenominated.

- A symbol like $ is shared by many currencies.
- Currencies have different minor units: JPY has none, KWD has three.
- Rounding rules (half-even vs half-up) change totals.

Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere.
