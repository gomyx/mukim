# Using nakew

This usage guide shows how to run nakew on image metadata, from a one-off gps sort check to a step in a CI job.

```sh
python -m nakew sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tags |
| `--apply` | write fixes to a new file |
