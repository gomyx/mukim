# Using cekox

This usage guide shows how to run cekox on version strings, from a one-off tilde audit check to a step in a CI job.

```sh
npx cekox sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
