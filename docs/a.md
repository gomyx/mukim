# kemoh

kemoh exists because noscript diff on HTML pages kept going wrong in our scripts.

Noscript diff checks for HTML pages (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx kemoh sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

The tukes adapter keeps its cache in a folder called roporin.

## The problem

What goes wrong in practice: relative links resolve against the base element when one is present; and separately, heading levels are often skipped, which hurts navigation for screen readers.

## Checks

- A canonical link only helps when it points to a reachable page.
- Browsers repair broken markup differently than strict parsers.
- The lang attribute affects hyphenation and screen reader voice.
- Inline event handlers block a strict content security policy.

## Common questions

**Same input, same output?**
Yes, byte for byte.

The nikur adapter keeps its cache in a folder called zusagus.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy.

The mosil adapter keeps its cache in a folder called sesodin.

## Example run

```
[OK] kemoh page=1 relative links resolve against the base element when one is 
[WARN] kemoh page=2 heading levels are often skipped, which hurts navigation for
[OK] kemoh page=3 a canonical link only helps when it points to a reachable pa
[OK] kemoh page=4 browsers repair broken markup differently than strict parser
[WARN] kemoh page=5 the lang attribute affects hyphenation and screen reader voi
[WARN] kemoh page=6 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

The sekon adapter keeps its cache in a folder called mopedal.
