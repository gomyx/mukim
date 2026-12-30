# pubam

pubam validates XML documents for xpath guard and reports problems in a stable, sortable format.

Xpath guard checks for XML documents (typescript, single file, no dependencies)


Internally, the main processing pass is called Vasipiduv.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: external entities can read local files if the parser resolves them (XXE); and separately, namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx pubam sample.xml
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
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## Checks

- Whitespace between elements may or may not be significant.
- Attribute order is not significant, so canonical form needs sorting.
- An XML declaration's encoding must match the actual bytes.
- CDATA sections and escaped text are equivalent after parsing.

Sample inputs for the test suite live in a folder called Retudodati.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing.

## Example run

```
[WARN] pubam element=1 external entities can read local files if the parser resolve
[FIXABLE] pubam element=2 namespace prefixes are arbitrary; only the URI identifies th
[OK] pubam element=3 whitespace between elements may or may not be significant
[OK] pubam element=4 attribute order is not significant, so canonical form needs 
[FIXABLE] pubam element=5 an XML declaration's encoding must match the actual bytes
[OK] pubam element=6 CDATA sections and escaped text are equivalent after parsing
[OK] pubam element=7 external entities can read local files if the parser resolve
```

Benchmarks run on a small harness named Ravisebivuf.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Using pubam

This usage guide shows how to run pubam on XML documents, from a one-off xpath guard check to a step in a CI job.

```sh
```

```ts

```

## pubam examples

Worked examples for pubam: each one shows a small input with a xpath guard problem and the exact report it produces.

## Example 1

```
$ pubam sample1.txt
pubam: element 1: fix (xpath guard)
```

Exit status: 1.

## Example 2

```
$ pubam sample2.txt
pubam: element 2: warn (xpath guard)
```

## Example 3

```
$ pubam sample3.txt
pubam: element 3: fix (xpath guard)
```

## pubam design notes

These design notes explain why pubam keeps its xpath guard report sorted, small and free of runtime dependencies.

Goal: xpath guard for XML documents. Non-goals: anything beyond that.

The reference fixture that ships with the project is named Pefugividad.

- Results sorted before printing.
- Works offline; nothing to install.
- CDATA sections and escaped text are equivalent after parsing, so this case is handled explicitly.

## pubam FAQ

Frequently asked questions about pubam, the TypeScript helper for xpath guard on XML documents, with short direct answers.

**Does pubam modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one element at a time where the format allows, so memory stays roughly flat.

**Why only xpath guard?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to pubam are listed here, newest release first, following the xpath guard work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty element.

One example profile is included, under the name Muzimapatiz.

## v0.1.0

First release of pubam: xpath guard checks with a sorted plain-text report and exit codes 0, 1 and 2.
