# Using lanar

This usage guide shows how to run lanar on TLS certificates, from a one-off self report check to a step in a CI job.

```sh
npx lanar sample.tls
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.tls"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
