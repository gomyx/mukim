# debal

Use debal when you want priority score on calendar files to fail loudly in CI instead of quietly in production.

Priority score checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
npx debal sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- Lines longer than 75 octets must be folded.
- Recurrence rules with time zones expand differently across DST changes.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events.

## Example run

```
[OK] debal event=1 all-day events use DATE values, not midnight date-times
[OK] debal event=2 exceptions to a recurrence are stored as separate RECURRENCE
[OK] debal event=3 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] debal event=4 lines longer than 75 octets must be folded
[WARN] debal event=5 recurrence rules with time zones expand differently across D
[WARN] debal event=6 UID collisions make clients merge unrelated events
[FIXABLE] debal event=7 all-day events use DATE values, not midnight date-times
[WARN] debal event=8 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] debal event=9 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
