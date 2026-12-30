# Using miget

This usage guide shows how to run miget on environment files, from a one-off ini trace check to a step in a CI job.

```sh
npx miget input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
