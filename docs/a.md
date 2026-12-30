# koxuk

koxuk checks environment files for var lint problems and prints a short, stable report you can diff in CI.

koxuk: compact env utility for var lint (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because multi-line values need quotes and are often mishandled. A related trap is that export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx koxuk input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones.

## Example report

```
koxuk: variable 1: fix - multi-line values need quotes and are often mishandled
koxuk: variable 2: ok - export prefixes are accepted by some loaders and not others
koxuk: variable 3: warn - .env files have no single standard for quoting or escaping
koxuk: variable 4: warn - secrets end up in .env files that get committed
koxuk: variable 5: warn - variable expansion like ${VAR} is loader-specific
koxuk: variable 6: warn - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## About this collection

This page is one of a set of small, single-purpose command-line tools written to the same plan. Each tool reads one kind of input, checks it against a short list of rules, and prints one line per finding. None of them needs a network connection or a configuration file. The tools share a style: flags only, strict by default, sorted output, and a fixture for every rule, so learning one of them means knowing how to run the others.
