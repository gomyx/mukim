# Using ranuh

This usage guide shows how to run ranuh on DNS records, from a one-off glue lint check to a step in a CI job.

```sh
npx ranuh sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
