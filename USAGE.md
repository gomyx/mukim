# Using vigih

This usage guide shows how to run vigih on JSON documents, from a one-off depth sort check to a step in a CI job.

```sh
npx vigih input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N documents |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
