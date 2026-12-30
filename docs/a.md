# gefun

gefun checks cron schedules for missed map problems and prints a short, stable report you can diff in CI.

gefun: compact cron utility for missed map (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because daylight-saving transitions can skip or repeat a scheduled hour. A related trap is that @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx gefun input.cron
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
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
gefun: expression 1: warn - daylight-saving transitions can skip or repeat a scheduled h
gefun: expression 2: ok - @reboot and other macros are not portable across schedulers
gefun: expression 3: ok - some implementations accept seconds as a sixth field and oth
gefun: expression 4: ok - time zones must be explicit or the host clock decides
gefun: expression 5: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
gefun: expression 6: ok - quiet hours spanning midnight need wrap-around logic
gefun: expression 7: warn - daylight-saving transitions can skip or repeat a scheduled h
gefun: expression 8: warn - @reboot and other macros are not portable across schedulers
gefun: expression 9: ok - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
