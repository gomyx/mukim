# Using fijah

This usage guide shows how to run fijah on TLS certificates, from a one-off issuer summary check to a step in a CI job.

```sh
npx fijah sample.tls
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
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
