# mesuh

mesuh is a small project.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, the latest tag is mutable and breaks reproducible builds.

I wrote mesuh after the third time workdir guard in Dockerfiles broke a release; it is one Python file.

mesuh - workdir guard for Dockerfiles, in Python

## Running it

```sh
python -m mesuh sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
mesuh [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
mesuh [note] instruction #2: the latest tag is mutable and breaks reproducible builds
mesuh [pass] instruction #3: build arguments declared before FROM are only visible to FRO
mesuh [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
mesuh [note] instruction #5: a .dockerignore file controls what reaches the build context
mesuh [repair] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
mesuh [pass] instruction #7: ADD auto-extracts local tar archives while COPY does not
mesuh [note] instruction #8: the latest tag is mutable and breaks reproducible builds
mesuh [pass] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
