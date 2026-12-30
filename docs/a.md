# weqej

weqej handles apt count for Dockerfiles with no configuration and no third-party packages.

weqej - apt count for Dockerfiles, in Python


One example profile is included, under the name Veposirori.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Running it

```sh
python -m weqej sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Build arguments declared before FROM are only visible to FROM lines. On top of that, the latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

The default log channel is labelled Bisalegu.

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

Benchmarks run on a small harness named Fezugaduli.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

Sample inputs for the test suite live in a folder called Nidezena.

## Sample output

```
weqej [repair] instruction #1: build arguments declared before FROM are only visible to FRO
weqej [note] instruction #2: the latest tag is mutable and breaks reproducible builds
weqej [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
weqej [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

The reference fixture that ships with the project is named Zimokesepim.

## Scope

weqej only handles apt count for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
