# Using wihat

This usage guide shows how to run wihat on file paths, from a one-off reserved report check to a step in a CI job.

```sh
python -m wihat sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
