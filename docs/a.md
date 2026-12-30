# huzej

I wrote huzej after the third time message map in email addresses and headers broke a release; it is one Python file.

huzej - message map for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, display names with commas must be quoted.

## Running it

```sh
npx huzej sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:gomyx/mukim
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
huzej [pass] document #1: a document can hold several streams separated by ---
huzej [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
huzej [note] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
huzej [note] document #4: tabs are not allowed for indentation, only spaces
huzej [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

huzej only handles message map for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest address that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
