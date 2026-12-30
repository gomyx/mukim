# dukur

Use dukur when you want allday trace on calendar files to fail loudly in CI instead of quietly in production.

Allday trace checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx dukur sample.ical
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
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |

## The problem

Edge cases drive this project. Example one: lines longer than 75 octets must be folded. Example two: recurrence rules with time zones expand differently across DST changes.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- UID collisions make clients merge unrelated events.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. VTIMEZONE blocks can disagree with the current IANA rules. All-day events use DATE values, not midnight date-times.

## Example run

```
[FIXABLE] dukur event=1 lines longer than 75 octets must be folded
[OK] dukur event=2 recurrence rules with time zones expand differently across D
[OK] dukur event=3 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] dukur event=4 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

dukur only handles allday trace for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
