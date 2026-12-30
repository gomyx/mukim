# Using xejik

This usage guide shows how to run xejik on JSON Web Tokens, from a one-off exp diff check to a step in a CI job.

```sh
python -m xejik sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
