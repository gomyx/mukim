# kezug

kezug checks environment files for bool fix problems and prints a short, stable report you can diff in CI.

kezug: compact env utility for bool fix (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx kezug input.env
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: .env files have no single standard for quoting or escaping, and export prefixes are accepted by some loaders and not others.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

.env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled.

## Example report

```
kezug: variable 1: warn - .env files have no single standard for quoting or escaping
kezug: variable 2: fix - export prefixes are accepted by some loaders and not others
kezug: variable 3: warn - secrets end up in .env files that get committed
kezug: variable 4: ok - variable expansion like ${VAR} is loader-specific
kezug: variable 5: ok - duplicate keys silently override earlier ones
kezug: variable 6: fix - multi-line values need quotes and are often mishandled
kezug: variable 7: warn - .env files have no single standard for quoting or escaping
kezug: variable 8: fix - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
