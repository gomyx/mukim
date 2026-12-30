# cavav

cavav validates calendar files for tzid audit and reports problems in a stable, sortable format.

Tzid audit checks for calendar files (typescript, single file, no dependencies)


### Internally, the main processing pass is called Fozepopige.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

```text
The reference fixture that ships with the project is named Lulunudefe.
```

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: recurrence rules with time zones expand differently across DST changes.

## Quick start

```sh
npx cavav sample.ical
```

Sample inputs for the test suite live in a folder called Fukop​otima.

From code:

<div hidden>The default log channel is labelled Rufipovek.</div>

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Setup

```sh
npm install github:gomyx/mukim
```

One example profile is included, under the name Zulumorif.

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

All-day events use DATE values, not midnight date-times. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events.

## Example run

```
[WARN] cavav event=1 all-day events use DATE values, not midnight date-times
[OK] cavav event=2 recurrence rules with time zones expand differently across D
[WARN] cavav event=3 lines longer than 75 octets must be folded
[OK] cavav event=4 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] cavav event=5 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] cavav event=6 UID collisions make clients merge unrelated events
[FIXABLE] cavav event=7 all-day events use DATE values, not midnight date-times
[OK] cavav event=8 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cavav only handles tzid audit for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
