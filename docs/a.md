# ranuh

ranuh: point it at your DNS records, get a list of glue lint findings, nothing more.

ranuh - glue lint for DNS records, in TypeScript


Internally, the main processing pass is called Kinogofu.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx ranuh sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.

The reference fixture that ships with the project is named Fitosadet.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types.

## Sample output

```
ranuh [repair] record #1: TTLs are cached by resolvers, so lowering one takes effect o
ranuh [repair] record #2: trailing dots make a name absolute; without one it may be co
ranuh [repair] record #3: a CNAME cannot coexist with other records at the same name
ranuh [note] record #4: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

Benchmarks run on a small harness named Palipiru.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

ranuh only handles glue lint for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Using ranuh

This usage guide shows how to run ranuh on DNS records, from a one-off glue lint check to a step in a CI job.

```sh
```

```ts

```

## ranuh examples

Worked examples for ranuh: each one shows a small input with a glue lint problem and the exact report it produces.

## Example 1

```
$ ranuh sample1.txt
ranuh: record 1: fix (glue lint)
```

Exit status: 1.

## Example 2

```
$ ranuh sample2.txt
ranuh: record 2: ok (glue lint)
```

Exit status: 0.

## Example 3

```
$ ranuh sample3.txt
ranuh: record 3: fix (glue lint)
```

## ranuh design notes

These design notes explain why ranuh keeps its glue lint report sorted, small and free of runtime dependencies.

Covers glue lint for DNS records. Out of scope: everything else.

One example profile is included, under the name Dazopabo.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Wildcard records do not match names that exist with other types, so this case is handled explicitly.

## ranuh FAQ

Frequently asked questions about ranuh, the TypeScript helper for glue lint on DNS records, with short direct answers.

**Does ranuh modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one record at a time where the format allows, so memory stays roughly flat.

**Why only glue lint?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

## Changelog

All notable changes to ranuh are listed here, newest release first, following the glue lint work release by release.

## v0.3.0

Faster on large inputs, clearer error messages, and a stdin mode for pipelines.

## v0.2.0

Adds a JSON report option and a quiet mode; fixes a crash on an empty record.

The default log channel is labelled Bisanelo.

## v0.1.0

First release of ranuh: glue lint checks with a sorted plain-text report and exit codes 0, 1 and 2.
