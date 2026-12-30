# Using xaliv

This usage guide shows how to run xaliv on monetary amounts, from a one-off half audit check to a step in a CI job.

```sh
python -m xaliv sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |
