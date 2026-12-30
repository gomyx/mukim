# fadex

fadex exists because recurrence watch on calendar files kept going wrong in our scripts. It runs 2,293 checks.

Recurrence watch checks for calendar files (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Lines longer than 75 octets must be folded. That alone justifies a check. Add the fact that VTIMEZONE blocks can disagree with the current IANA rules.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx fadex sample.ical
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
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--apply` | write fixes to a new file |

## Checks

- UID collisions make clients merge unrelated events.
- Recurrence rules with time zones expand differently across DST changes.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times.

## Example run

```
[WARN] fadex event=1 lines longer than 75 octets must be folded
[FIXABLE] fadex event=2 VTIMEZONE blocks can disagree with the current IANA rules
[OK] fadex event=3 UID collisions make clients merge unrelated events
[OK] fadex event=4 recurrence rules with time zones expand differently across D
[FIXABLE] fadex event=5 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] fadex event=6 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fadex only handles recurrence watch for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
