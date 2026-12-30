# vabug

vabug handles apt guard for Dockerfiles with no configuration and no third-party packages.

vabug - apt guard for Dockerfiles, in TypeScript


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vabug sample.docker
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.docker"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, ADD auto-extracts local tar archives while COPY does not.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
vabug [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
vabug [note] instruction #2: ADD auto-extracts local tar archives while COPY does not
vabug [note] instruction #3: build arguments declared before FROM are only visible to FRO
vabug [note] instruction #4: each RUN line creates a layer, so cleanup in a later line do
vabug [note] instruction #5: a .dockerignore file controls what reaches the build context
vabug [note] instruction #6: the latest tag is mutable and breaks reproducible builds
vabug [note] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
vabug [pass] instruction #8: ADD auto-extracts local tar archives while COPY does not
vabug [repair] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
