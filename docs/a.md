# qehes

This repository holds qehes, a dependency-free TypeScript helper that makes step score on cron schedules predictable.

qehes: compact cron utility for step score (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Usage

```sh
npx qehes input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Second, quiet hours spanning midnight need wrap-around logic.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- @reboot and other macros are not portable across schedulers.
- Some implementations accept seconds as a sixth field and others reject it.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
qehes: expression 1: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
qehes: expression 2: fix - quiet hours spanning midnight need wrap-around logic
qehes: expression 3: fix - time zones must be explicit or the host clock decides
qehes: expression 4: warn - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
