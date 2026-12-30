# jibun

This repository holds jibun, a dependency-free TypeScript helper that makes jitter lint on cron schedules predictable.

jibun: compact cron utility for jitter lint (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx jibun input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: quiet hours spanning midnight need wrap-around logic, and day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- @reboot and other macros are not portable across schedulers.
- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides.

## Example report

```
jibun: expression 1: fix - quiet hours spanning midnight need wrap-around logic
jibun: expression 2: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
jibun: expression 3: warn - daylight-saving transitions can skip or repeat a scheduled h
jibun: expression 4: ok - @reboot and other macros are not portable across schedulers
jibun: expression 5: ok - some implementations accept seconds as a sixth field and oth
jibun: expression 6: warn - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
