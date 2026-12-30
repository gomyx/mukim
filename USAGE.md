# Using vupax

This usage guide shows how to run vupax on monetary amounts, from a one-off negative guard check to a step in a CI job.

```sh
python -m vupax sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N amounts |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
