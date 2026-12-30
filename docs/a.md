# larul

larul validates calendar files for all score and reports problems in a stable, sortable format.

All score checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: UID collisions make clients merge unrelated events; and separately, recurrence rules with time zones expand differently across DST changes.

## Quick start

```sh
npx larul sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Lines longer than 75 octets must be folded.
- All-day events use DATE values, not midnight date-times.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. Lines longer than 75 octets must be folded. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[WARN] larul event=1 UID collisions make clients merge unrelated events
[FIXABLE] larul event=2 recurrence rules with time zones expand differently across D
[FIXABLE] larul event=3 lines longer than 75 octets must be folded
[WARN] larul event=4 all-day events use DATE values, not midnight date-times
[WARN] larul event=5 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] larul event=6 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

larul only handles all score for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest event that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
