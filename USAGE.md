# Using givom

This usage guide shows how to run givom on image metadata, from a one-off text check check to a step in a CI job.

```sh
python -m givom sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
