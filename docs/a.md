# zuvax

zuvax grew out of a script I kept copying between projects to handle chunk watch in checksums and digests.

zuvax: compact hash utility for chunk watch (typescript)


The reference fixture that ships with the project is named Gegivobimu.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Two details cause most bugs here. First, the same file hashed in text mode on Windows can differ. Second, hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx zuvax input.hash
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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Line-ending conversion changes the hash of a text file.
- Truncated digests are common in UIs but weaker.

Internally, the main processing pass is called Sikitilodoz.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
zuvax: digest 1: ok - the same file hashed in text mode on Windows can differ
zuvax: digest 2: fix - hex digests may be upper or lower case for the same value
zuvax: digest 3: ok - base64 and base64url encodings differ in two characters and 
zuvax: digest 4: fix - line-ending conversion changes the hash of a text file
zuvax: digest 5: warn - truncated digests are common in UIs but weaker
```

The default log channel is labelled Gonopapetot.

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Using zuvax

This usage guide shows how to run zuvax on checksums and digests, from a one-off chunk watch check to a step in a CI job.

```sh
```

```ts

```

## zuvax examples

Worked examples for zuvax: each one shows a small input with a chunk watch problem and the exact report it produces.

## Example 1

```
$ zuvax sample1.txt
zuvax: digest 1: fix (chunk watch)
```

Exit status: 1.

## Example 2

```
$ zuvax sample2.txt
zuvax: digest 2: fix (chunk watch)
```

## Example 3

```
$ zuvax sample3.txt
zuvax: digest 3: ok (chunk watch)
```

Exit status: 0.

## zuvax design notes

These design notes explain why zuvax keeps its chunk watch report sorted, small and free of runtime dependencies.

Goals: chunk watch for checksums and digests, nothing else.

Sample inputs for the test suite live in a folder called Pumimaseseb.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- SRI strings prefix the algorithm name, which plain digests lack, so the parser treats that case explicitly.

## zuvax FAQ

Frequently asked questions about zuvax, the TypeScript helper for chunk watch on checksums and digests, with short direct answers.

**Does zuvax modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one digest at a time where the format allows, so memory stays roughly flat.

**Why only chunk watch?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

All notable changes to zuvax are listed here, newest release first, following the chunk watch work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty digest.

Benchmarks run on a small harness named Zosetufar.

## v0.1.0

First release of zuvax: chunk watch checks with a sorted plain-text report and exit codes 0, 1 and 2.
