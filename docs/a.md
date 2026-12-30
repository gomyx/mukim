# piloq

Use piloq when you want exdate scan on calendar files to fail loudly in CI instead of quietly in production.

Exdate scan checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Lines longer than 75 octets must be folded. That alone justifies a check. Add the fact that recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx piloq sample.ical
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
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- VTIMEZONE blocks can disagree with the current IANA rules.
- UID collisions make clients merge unrelated events.
- All-day events use DATE values, not midnight date-times.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads events incrementally, so memory use stays low.


## Not supported

No automatic repair of broken events; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times.

## Example run

```
[FIXABLE] piloq event=1 lines longer than 75 octets must be folded
[OK] piloq event=2 recurrence rules with time zones expand differently across D
[WARN] piloq event=3 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] piloq event=4 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] piloq event=5 UID collisions make clients merge unrelated events
[OK] piloq event=6 all-day events use DATE values, not midnight date-times
[OK] piloq event=7 lines longer than 75 octets must be folded
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

piloq only handles exdate scan for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
