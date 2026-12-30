# Using vabug

This usage guide shows how to run vabug on Dockerfiles, from a one-off apt guard check to a step in a CI job.

```sh
npx vabug sample.docker
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.docker"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
