# kedil

kedil checks environment files for dotenv scan problems and prints a short, stable report you can diff in CI.

kedil: compact env utility for dotenv scan (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Usage

```sh
npx kedil input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, secrets end up in .env files that get committed. Second, multi-line values need quotes and are often mishandled.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping.

## Example report

```
kedil: variable 1: fix - secrets end up in .env files that get committed
kedil: variable 2: fix - multi-line values need quotes and are often mishandled
kedil: variable 3: warn - export prefixes are accepted by some loaders and not others
kedil: variable 4: fix - variable expansion like ${VAR} is loader-specific
kedil: variable 5: warn - duplicate keys silently override earlier ones
kedil: variable 6: fix - .env files have no single standard for quoting or escaping
kedil: variable 7: ok - secrets end up in .env files that get committed
kedil: variable 8: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
