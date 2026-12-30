# Using qomuq

This usage guide shows how to run qomuq on URLs, from a one-off scheme diff check to a step in a CI job.

```sh
python -m qomuq sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
