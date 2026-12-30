# nused

nused validates calendar files for priority scan and reports problems in a stable, sortable format.

Priority scan checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx nused sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## The problem

Edge cases drive this project. Example one: UID collisions make clients merge unrelated events. Example two: VTIMEZONE blocks can disagree with the current IANA rules.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

UID collisions make clients merge unrelated events. VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded.

## Example run

```
[FIXABLE] nused event=1 UID collisions make clients merge unrelated events
[OK] nused event=2 VTIMEZONE blocks can disagree with the current IANA rules
[OK] nused event=3 recurrence rules with time zones expand differently across D
[OK] nused event=4 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] nused event=5 all-day events use DATE values, not midnight date-times
[WARN] nused event=6 lines longer than 75 octets must be folded
[WARN] nused event=7 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nused only handles priority scan for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
