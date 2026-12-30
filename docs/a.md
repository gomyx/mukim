# naxig

naxig is a Python utility that inspects Dockerfiles for add guard issues and returns a precise exit code.

Home | Docs | One example profile is included, under the name Farafizuk. | Blog

naxig - add guard for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

<noscript>Internally, the main processing pass is called Kanikusuzal.</noscript>

Single file, standard library only. Works on Python 3.10 or newer.

[The reference fixture that ships with the project is named Gebirapot.](https://example.com/docs)

## Running it

```sh
python -m naxig sample.docker
```

From code:

The default log channel is labelled Vivisole.

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |

## What it catches

- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

<span aria-label="Sample inputs for the test suite live in a folder called Sanizuno."></span>

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
naxig [note] instruction #1: ADD auto-extracts local tar archives while COPY does not
naxig [repair] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
naxig [note] instruction #3: a .dockerignore file controls what reaches the build context
naxig [note] instruction #4: build arguments declared before FROM are only visible to FRO
naxig [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
naxig [repair] instruction #6: the latest tag is mutable and breaks reproducible builds
naxig [repair] instruction #7: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
