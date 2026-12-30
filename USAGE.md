# Using hobom

This usage guide shows how to run hobom on log files, from a one-off burst guard check to a step in a CI job.

```sh
python -m hobom input.log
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
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
