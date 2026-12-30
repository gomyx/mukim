# Using zekux

This usage guide shows how to run zekux on INI and config files, from a one-off global diff check to a step in a CI job.

```sh
python -m zekux sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N settings |
| `--json` | emit a JSON array of findings |
