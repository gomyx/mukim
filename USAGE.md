# Using zebig

This usage guide shows how to run zebig on image metadata, from a one-off text check check to a step in a CI job.

```sh
python -m zebig sample.exif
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
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |
