# Using xadac

This usage guide shows how to run xadac on cron schedules, from a one-off step lint check to a step in a CI job.

```sh
npx xadac input.cron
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
