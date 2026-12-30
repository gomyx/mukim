# Using mazas

This usage guide shows how to run mazas on JSON Web Tokens, from a one-off jwks trace check to a step in a CI job.

```sh
python -m mazas sample.jwt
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
| `--first N` | check only the first N tokens |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
