# qajiz

qajiz validates HTML pages for canonical lint and reports problems in a stable, sortable format.

Canonical lint checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
npx qajiz sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: heading levels are often skipped, which hurts navigation for screen readers; and separately, inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Checks

- A canonical link only helps when it points to a reachable page.
- Relative links resolve against the base element when one is present.
- Browsers repair broken markup differently than strict parsers.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N pages |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice.

## Example run

```
[OK] qajiz page=1 heading levels are often skipped, which hurts navigation for
[OK] qajiz page=2 inline event handlers block a strict content security policy
[OK] qajiz page=3 a canonical link only helps when it points to a reachable pa
[OK] qajiz page=4 relative links resolve against the base element when one is 
[OK] qajiz page=5 browsers repair broken markup differently than strict parser
[WARN] qajiz page=6 the lang attribute affects hyphenation and screen reader voi
[OK] qajiz page=7 heading levels are often skipped, which hurts navigation for
[OK] qajiz page=8 inline event handlers block a strict content security policy
[OK] qajiz page=9 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
