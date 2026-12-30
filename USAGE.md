# Using gejod

This usage guide shows how to run gejod on color values, from a one-off gray map check to a step in a CI job.

```sh
npx gejod sample.color
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.color"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
