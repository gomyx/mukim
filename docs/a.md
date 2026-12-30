# jepex

jepex validates calendar files for rdate diff and reports problems in a stable, sortable format.

Rdate diff checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx jepex sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: UID collisions make clients merge unrelated events; and separately, recurrence rules with time zones expand differently across DST changes.

## Checks

- Lines longer than 75 octets must be folded.
- All-day events use DATE values, not midnight date-times.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads events incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[OK] jepex event=1 UID collisions make clients merge unrelated events
[FIXABLE] jepex event=2 recurrence rules with time zones expand differently across D
[OK] jepex event=3 lines longer than 75 octets must be folded
[WARN] jepex event=4 all-day events use DATE values, not midnight date-times
[WARN] jepex event=5 exceptions to a recurrence are stored as separate RECURRENCE
[OK] jepex event=6 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] jepex event=7 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jepex only handles rdate diff for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
