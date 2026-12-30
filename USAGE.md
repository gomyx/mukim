# Using hafos

This usage guide shows how to run hafos on JSON documents, from a one-off reply report check to a step in a CI job.

```sh
python -m hafos input.json
```

Or from code:

```python
from main import run

status = run(["--report", "data.json"])
print(status)
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
