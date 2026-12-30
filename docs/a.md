# wuhut

wuhut handles doc audit for YAML documents with no configuration and no third-party packages.

wuhut - doc audit for YAML documents, in TypeScript

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

- The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:gomyx/mukim
```

- Single file, standard library only.
- Works on Node 20 or newer.

## Running it

```sh
npx wuhut sample.yaml
```

- From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

- Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

## Known gaps

- Malformed documents are flagged, not repaired.

## Helping out

- If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
wuhut [note] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wuhut [pass] document #2: anchors and aliases can expand exponentially (the billion la
wuhut [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
wuhut [repair] document #4: a document can hold several streams separated by ---
wuhut [pass] document #5: tabs are not allowed for indentation, only spaces
wuhut [pass] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
wuhut [note] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

- Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly.
- A fixed bug gets a new fixture.

## Choices made

- Ambiguity is reported, never guessed.
- Output is ordered and reproducible.
- Flags only, no config file.

## History

- v0.1.0: initial tagged release.
