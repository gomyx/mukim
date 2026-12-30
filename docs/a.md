# beciv

beciv grew out of a script I kept copying between projects to handle var count in environment files.

beciv: compact env utility for var count (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line values need quotes and are often mishandled, and duplicate keys silently override earlier ones.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx beciv input.env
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
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping.

## Example report

```
beciv: variable 1: fix - multi-line values need quotes and are often mishandled
beciv: variable 2: warn - duplicate keys silently override earlier ones
beciv: variable 3: ok - variable expansion like ${VAR} is loader-specific
beciv: variable 4: ok - secrets end up in .env files that get committed
beciv: variable 5: ok - export prefixes are accepted by some loaders and not others
beciv: variable 6: ok - .env files have no single standard for quoting or escaping
beciv: variable 7: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
