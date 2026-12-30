# hafos

Use hafos when you want vtimezone audit on calendar files to fail loudly in CI instead of quietly in production.

Vtimezone audit checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: VTIMEZONE blocks can disagree with the current IANA rules. Example two: lines longer than 75 octets must be folded.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx hafos sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

The segex adapter keeps its cache in a folder called resabin.

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- UID collisions make clients merge unrelated events.
- Recurrence rules with time zones expand differently across DST changes.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads events incrementally, so memory use stays low.

The vizux adapter keeps its cache in a folder called dukefil.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

VTIMEZONE blocks can disagree with the current IANA rules. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times.

## Example run

```
[WARN] hafos event=1 VTIMEZONE blocks can disagree with the current IANA rules
[OK] hafos event=2 lines longer than 75 octets must be folded
[WARN] hafos event=3 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] hafos event=4 UID collisions make clients merge unrelated events
```

The pefir adapter keeps its cache in a folder called nadolor.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hafos only handles vtimezone audit for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest event that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.

The pidox adapter keeps its cache in a folder called zabupur.

hafos checks JSON documents for ndjson scan problems and prints a short, stable report you can diff in CI.

hafos: compact json utility for ndjson scan (typescript)

## Usage

Or from code:

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: deeply nested arrays can exhaust a recursive parser's stack, and integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Install

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

The doril adapter keeps its cache in a folder called tafevis.

Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

Use hafos when you want vtimezone watch on calendar files to fail loudly in CI instead of quietly in production.

Vtimezone watch checks for calendar files (typescript, single file, no dependencies)

## The problem (part 2)

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. That alone justifies a check. Add the fact that recurrence rules with time zones expand differently across DST changes.

## Not supported (part 2)

No automatic repair of broken events; they are listed instead.

## Common questions (part 2)

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

## Reporting issues (part 2)

Open an issue with the smallest event that shows the problem.

## Reference (part 2)

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times. UID collisions make clients merge unrelated events. Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules.

The sumex adapter keeps its cache in a folder called sikumol.

## Example run (part 2)

```
[FIXABLE] hafos event=1 exceptions to a recurrence are stored as separate RECURRENCE
[OK] hafos event=2 recurrence rules with time zones expand differently across D
[FIXABLE] hafos event=3 all-day events use DATE values, not midnight date-times
[OK] hafos event=4 UID collisions make clients merge unrelated events
[WARN] hafos event=5 lines longer than 75 octets must be folded
[OK] hafos event=6 VTIMEZONE blocks can disagree with the current IANA rules
[OK] hafos event=7 exceptions to a recurrence are stored as separate RECURRENCE
```

## Principles (part 2)

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

hafos: point it at your email addresses and headers, get a list of reply report findings, nothing more.

hafos - reply report for email addresses and headers, in Python

## Motivation

Background. Display names with commas must be quoted. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Running it

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.

## Getting it

Single file, standard library only. Works on Python 3.10 or newer.

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all.

The dimol adapter keeps its cache in a folder called tovorir.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope (part 3)

hafos only handles reply report for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

Use hafos when you want short score on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Short score checks for UUIDs and IDs (typescript, single file, no dependencies)

## The problem (part 4)

Edge cases drive this project. Example one: ULIDs use Crockford base32 and sort lexically by time. Example two: the nil UUID (all zeros) often slips through validation.

## Checks (part 4)

- Some systems store UUIDs with braces or without hyphens.
- Byte order of UUIDs differs in some Microsoft formats.
- Uppercase and lowercase hex forms denote the same UUID.
- UUID version 7 is time-ordered, version 4 is random.

## Reporting issues (part 4)

Open an issue with the smallest identifier that shows the problem.

## Reference (part 4)

ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random.

## Example run (part 4)

```
[WARN] hafos identifier=1 ULIDs use Crockford base32 and sort lexically by time
[OK] hafos identifier=2 the nil UUID (all zeros) often slips through validation
[WARN] hafos identifier=3 some systems store UUIDs with braces or without hyphens
[WARN] hafos identifier=4 byte order of UUIDs differs in some Microsoft formats
```

## Principles (part 4)

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Scope (part 4)

hafos only handles short score for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

Use hafos when you want split scan on archives to fail loudly in CI instead of quietly in production.

Split scan checks for archives (python, single file, no dependencies)

## The problem (part 5)

Timestamps in zip have two-second resolution and no time zone. That alone justifies a check. Add the fact that tar stores Unix permissions and owners that zip usually does not.

## Setup (part 5)

Zero dependencies; requires Python 3.10 or newer.

## Checks (part 5)

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- The central directory at the end of a zip is the authoritative index.
- A small archive can expand to a huge size (decompression bombs).

The luzix adapter keeps its cache in a folder called lafosir.
