# zetiq

This repository holds zetiq, a dependency-free TypeScript helper that makes export trace on environment files predictable.

zetiq: compact env utility for export trace (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx zetiq input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |

## Why

The tool exists because duplicate keys silently override earlier ones. A related trap is that secrets end up in .env files that get committed.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.
- Variable expansion like ${VAR} is loader-specific.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific.

## Example report

```
zetiq: variable 1: ok - duplicate keys silently override earlier ones
zetiq: variable 2: fix - secrets end up in .env files that get committed
zetiq: variable 3: warn - multi-line values need quotes and are often mishandled
zetiq: variable 4: warn - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

zetiq only handles export trace for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
