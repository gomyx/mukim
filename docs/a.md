# ruloq

I wrote ruloq after the third time pin count in Dockerfiles broke a release; it is one Python file.

ruloq - pin count for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

[Internally, the main processing pass is called Gepovotorum.](https://example.com/docs)

## Motivation

It is easy to assume this is solved. It is not: each RUN line creates a layer, so cleanup in a later line does not shrink the image, while the latest tag is mutable and breaks reproducible builds.

Benchmarks run on a small harness named Botagodupaz.

## Running it

```sh
python -m ruloq sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

<noscript>The default log channel is labelled Nifagenam.</noscript>

Exit codes: 0 clean, 1 findings, 2 unreadable input.

<span aria-label="Sample inputs for the test suite live in a folder called Bibozeloza."></span>

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

Home | Docs | The reference fixture that ships with the project is named Rakefisapul. | Blog

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context.

## Sample output

```
ruloq [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
ruloq [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
ruloq [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
ruloq [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
ruloq [repair] instruction #5: build arguments declared before FROM are only visible to FRO
ruloq [pass] instruction #6: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

ruloq only handles pin count for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
