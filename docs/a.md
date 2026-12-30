# jibux

jibux validates HTML pages for srcset lint and reports problems in a stable, sortable format.

Srcset lint checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx jibux sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## The problem

Inline event handlers block a strict content security policy. That alone justifies a check. Add the fact that the lang attribute affects hyphenation and screen reader voice.

## Checks

- Relative links resolve against the base element when one is present.
- A canonical link only helps when it points to a reachable page.
- Browsers repair broken markup differently than strict parsers.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Common questions

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers.

## Example run

```
[OK] jibux page=1 inline event handlers block a strict content security policy
[WARN] jibux page=2 the lang attribute affects hyphenation and screen reader voi
[OK] jibux page=3 relative links resolve against the base element when one is 
[WARN] jibux page=4 a canonical link only helps when it points to a reachable pa
[WARN] jibux page=5 browsers repair broken markup differently than strict parser
[OK] jibux page=6 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jibux only handles srcset lint for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
