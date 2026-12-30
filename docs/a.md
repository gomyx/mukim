# balik

balik checks cron schedules for lease trace problems and prints a short, stable report you can diff in CI.

balik: compact cron utility for lease trace (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx balik input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, some implementations accept seconds as a sixth field and others reject it. Second, daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides.

## Example report

```
balik: expression 1: warn - some implementations accept seconds as a sixth field and oth
balik: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
balik: expression 3: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
balik: expression 4: ok - @reboot and other macros are not portable across schedulers
balik: expression 5: fix - quiet hours spanning midnight need wrap-around logic
balik: expression 6: fix - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
