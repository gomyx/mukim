# juhok

juhok is a small TypeScript tool for flag scan on environment files: it reads input, reports what it finds, and exits with a clear status code.

juhok: compact env utility for flag scan (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx juhok input.env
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
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, .env files have no single standard for quoting or escaping. Second, variable expansion like ${VAR} is loader-specific.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.
- Duplicate keys silently override earlier ones.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

.env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled.

## Example report

```
juhok: variable 1: fix - .env files have no single standard for quoting or escaping
juhok: variable 2: warn - variable expansion like ${VAR} is loader-specific
juhok: variable 3: ok - secrets end up in .env files that get committed
juhok: variable 4: fix - export prefixes are accepted by some loaders and not others
juhok: variable 5: ok - duplicate keys silently override earlier ones
juhok: variable 6: fix - multi-line values need quotes and are often mishandled
juhok: variable 7: warn - .env files have no single standard for quoting or escaping
juhok: variable 8: ok - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
