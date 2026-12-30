# Using tuqif

This usage guide shows how to run tuqif on INI and config files, from a one-off continuation sort check to a step in a CI job.

```sh
python -m tuqif sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N settings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
