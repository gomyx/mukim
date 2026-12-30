# Using lupil

This usage guide shows how to run lupil on log files, from a one-off err sort check to a step in a CI job.

```sh
python -m lupil input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
