# Using vubac

This usage guide shows how to run vubac on color values, from a one-off hue summary check to a step in a CI job.

```sh
npx vubac sample.color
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
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
