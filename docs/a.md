# wilih

wilih: point it at your DNS records, get a list of wildcard fix findings, nothing more.

wilih - wildcard fix for DNS records, in TypeScript

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

- It is easy to assume this is solved.
- It is not: SPF allows at most 10 DNS lookups during evaluation, while a CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/mukim
```

- Single file, standard library only.
- Works on Node 20 or newer.

## Running it

```sh
npx wilih sample.dns
```

- From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

- Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

## Known gaps

- Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

- Patches with a fixture are easy to merge.

## Notes on DNS records

- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
wilih [note] record #1: SPF allows at most 10 DNS lookups during evaluation
wilih [note] record #2: a CNAME cannot coexist with other records at the same name
wilih [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
wilih [repair] record #4: TXT records longer than 255 bytes are split into several str
wilih [pass] record #5: wildcard records do not match names that exist with other ty
```

## Tests

- Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly.
- A fixed bug gets a new fixture.

## Choices made

- Findings go to stdout, diagnostics to stderr.
- Strict by default, with flags to loosen.
- Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

- wilih only handles wildcard fix for DNS records.
- Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
