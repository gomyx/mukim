# vowet

vowet grew out of a script I kept copying between projects to handle window guard in cron schedules.

vowet: compact cron utility for window guard (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vowet input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, time zones must be explicit or the host clock decides. Second, @reboot and other macros are not portable across schedulers.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Some implementations accept seconds as a sixth field and others reject it.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
vowet: expression 1: warn - time zones must be explicit or the host clock decides
vowet: expression 2: fix - @reboot and other macros are not portable across schedulers
vowet: expression 3: fix - quiet hours spanning midnight need wrap-around logic
vowet: expression 4: fix - some implementations accept seconds as a sixth field and oth
vowet: expression 5: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
vowet: expression 6: fix - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
