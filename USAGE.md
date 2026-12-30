# Using pedem

This usage guide shows how to run pedem on JSON Web Tokens, from a one-off jwe count check to a step in a CI job.

```sh
python -m pedem sample.jwt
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
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
