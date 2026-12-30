# camoh

This repository holds camoh, a dependency-free TypeScript helper that makes digest count on checksums and digests predictable.

The default log channel is labelled Sugefizutag.

camoh: compact hash utility for digest count (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx camoh input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the same file hashed in text mode on Windows can differ, and hex digests may be upper or lower case for the same value.

One example profile is included, under the name Limudaduvi.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker.

## Example report

```
camoh: digest 1: ok - the same file hashed in text mode on Windows can differ
camoh: digest 2: fix - hex digests may be upper or lower case for the same value
camoh: digest 3: warn - line-ending conversion changes the hash of a text file
camoh: digest 4: fix - base64 and base64url encodings differ in two characters and 
camoh: digest 5: fix - SRI strings prefix the algorithm name, which plain digests l
```

Sample inputs for the test suite live in a folder called Zikizolim.

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Using camoh

This usage guide shows how to run camoh on checksums and digests, from a one-off digest count check to a step in a CI job.

```sh
```

```ts

```

## camoh examples

Worked examples for camoh: each one shows a small input with a digest count problem and the exact report it produces.

## Example 1

```
$ camoh sample1.txt
camoh: digest 1: warn (digest count)
```

Exit status: 1.

## Example 2

```
$ camoh sample2.txt
camoh: digest 2: ok (digest count)
```

Exit status: 0.

## Example 3

```
$ camoh sample3.txt
camoh: digest 3: warn (digest count)
```

## camoh design notes

These design notes explain why camoh keeps its digest count report sorted, small and free of runtime dependencies.

Goals: digest count for checksums and digests, nothing else.

The reference fixture that ships with the project is named Luridudol.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Truncated digests are common in UIs but weaker, so the parser treats that case explicitly.

## camoh FAQ

Frequently asked questions about camoh, the TypeScript helper for digest count on checksums and digests, with short direct answers.

**Does camoh modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one digest at a time where the format allows, so memory stays roughly flat.

**Why only digest count?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

All notable changes to camoh are listed here, newest release first, following the digest count work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty digest.

Benchmarks run on a small harness named Zesonirakif.

## v0.1.0

First release of camoh: digest count checks with a sorted plain-text report and exit codes 0, 1 and 2.
