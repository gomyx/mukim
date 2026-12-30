# Using rurev

This usage guide shows how to run rurev on log files, from a one-off field diff check to a step in a CI job.

```sh
python -m rurev input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
