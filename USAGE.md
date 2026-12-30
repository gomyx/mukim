# Using qoqav

This usage guide shows how to run qoqav on geographic coordinates, from a one-off route report check to a step in a CI job.

```sh
npx qoqav sample.geo
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.geo"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
