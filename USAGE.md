# Using mafow

This usage guide shows how to run mafow on archives, from a one-off central dir check to a step in a CI job.

```sh
python -m mafow sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |
| `--apply` | write fixes to a new file |
