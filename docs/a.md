# mufen

mufen is a Python utility that inspects Dockerfiles for apt trace issues and returns a precise exit code.

mufen - apt trace for Dockerfiles, in Python


## Motivation

It is easy to assume this is solved. It is not: each RUN line creates a layer, so cleanup in a later line does not shrink the image, while ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m mufen sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |

## Sample output

```
mufen [note] instruction #1: each RUN line creates a layer, so cleanup in a later line do
mufen [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
mufen [pass] instruction #3: build arguments declared before FROM are only visible to FRO
mufen [note] instruction #4: the latest tag is mutable and breaks reproducible builds
mufen [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
mufen [note] instruction #6: a .dockerignore file controls what reaches the build context
mufen [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
```
