# Using qocub

This usage guide shows how to run qocub on image metadata, from a one-off text check check to a step in a CI job.

```sh
python -m qocub sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
