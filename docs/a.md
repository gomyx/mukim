# joveg

joveg exists because alarm score on calendar files kept going wrong in our scripts. It answers in 48 ms.

Alarm score checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
npx joveg sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: lines longer than 75 octets must be folded. Example two: VTIMEZONE blocks can disagree with the current IANA rules.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Checks

- All-day events use DATE values, not midnight date-times.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- UID collisions make clients merge unrelated events.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes.

## Example run

```
[OK] joveg event=1 lines longer than 75 octets must be folded
[FIXABLE] joveg event=2 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] joveg event=3 all-day events use DATE values, not midnight date-times
[WARN] joveg event=4 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] joveg event=5 UID collisions make clients merge unrelated events
[OK] joveg event=6 recurrence rules with time zones expand differently across D
[WARN] joveg event=7 lines longer than 75 octets must be folded
[OK] joveg event=8 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] joveg event=9 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
