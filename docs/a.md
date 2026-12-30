# qicim

qicim is a Python utility that inspects Dockerfiles for arg watch issues and returns a precise exit code.

qicim - arg watch for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. Build arguments declared before FROM are only visible to FROM lines. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m qicim sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context.

## Sample output

```
qicim [repair] instruction #1: build arguments declared before FROM are only visible to FRO
qicim [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
qicim [note] instruction #3: the latest tag is mutable and breaks reproducible builds
qicim [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
qicim [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
qicim [note] instruction #6: a .dockerignore file controls what reaches the build context
qicim [note] instruction #7: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qicim only handles arg watch for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
