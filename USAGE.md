# Using mehil

This usage guide shows how to run mehil on color values, from a one-off colorblind trace check to a step in a CI job.

```sh
npx mehil sample.color
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.color"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
