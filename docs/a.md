# takom

Use takom when you want busy watch on calendar files to fail loudly in CI instead of quietly in production.

Busy watch checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: VTIMEZONE blocks can disagree with the current IANA rules.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx takom sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- UID collisions make clients merge unrelated events.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events.

## Example run

```
[FIXABLE] takom event=1 all-day events use DATE values, not midnight date-times
[OK] takom event=2 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] takom event=3 recurrence rules with time zones expand differently across D
[WARN] takom event=4 lines longer than 75 octets must be folded
[WARN] takom event=5 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] takom event=6 UID collisions make clients merge unrelated events
[OK] takom event=7 all-day events use DATE values, not midnight date-times
[OK] takom event=8 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] takom event=9 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
