# pacem

pacem validates calendar files for priority diff and reports problems in a stable, sortable format.

Priority diff checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: UID collisions make clients merge unrelated events; and separately, exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx pacem sample.ical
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
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- Lines longer than 75 octets must be folded.
- VTIMEZONE blocks can disagree with the current IANA rules.
- All-day events use DATE values, not midnight date-times.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads events incrementally, so memory use stays low.


## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times.

## Example run

```
[FIXABLE] pacem event=1 UID collisions make clients merge unrelated events
[OK] pacem event=2 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] pacem event=3 recurrence rules with time zones expand differently across D
[WARN] pacem event=4 lines longer than 75 octets must be folded
[FIXABLE] pacem event=5 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] pacem event=6 all-day events use DATE values, not midnight date-times
[OK] pacem event=7 UID collisions make clients merge unrelated events
[OK] pacem event=8 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] pacem event=9 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
