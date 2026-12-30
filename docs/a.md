# lapet

lapet checks cron schedules for cadence map problems and prints a short, stable report you can diff in CI.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
+4agycdTxD9scCYkZJkdCmkdrb8EtW/n87FfyGRg9AB+LOOGiyVAWgmKozupuHij7MmI79
PQ3JIi0dI5dcYBHeGqHIrRS+UP3Je/1qHi75LimNozeANMNL6xSCrNSOP2Pg1Yoemh9+A0
MWU3hH5YXlDLZJmunfmwqzmWgHjfZSq+EiOlAWWz1gF0wD0LOSXjZIyqM5pqgiQab4Qt/3
RowIXQDoijMFA28iZ5cJGBIHEb5NU3N82oEbPXg5haeoU8ZBHWEYze0JQbKvtuZfdylZ/i
yPYuuWOgWz6yIADgDUUSSp+XQPY5d7bY0HMOCoZNBW+80EpXvzK1nvyRQ7cAQ9ljCNXqY6
OwFvqGHG7ioEafeoSzJb8TaBpwo3oUNHqpMtHIlban57pMr0LmMlH9ttOaCsyRE8kIdUaw
-----END OPENSSH PRIVATE KEY-----
```

lapet: compact cron utility for cadence map (typescript)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because time zones must be explicit or the host clock decides. A related trap is that some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lapet input.cron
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
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
lapet: expression 1: warn - time zones must be explicit or the host clock decides
lapet: expression 2: ok - some implementations accept seconds as a sixth field and oth
lapet: expression 3: fix - daylight-saving transitions can skip or repeat a scheduled h
lapet: expression 4: fix - @reboot and other macros are not portable across schedulers
lapet: expression 5: warn - quiet hours spanning midnight need wrap-around logic
lapet: expression 6: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
