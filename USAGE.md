# Using qefud

This usage guide shows how to run qefud on JSON Web Tokens, from a one-off sub guard check to a step in a CI job.

```sh
python -m qefud sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |
