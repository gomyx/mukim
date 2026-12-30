# wizir

wizir exists because button audit on HTML pages kept going wrong in our scripts.

Button audit checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: the lang attribute affects hyphenation and screen reader voice; and separately, a canonical link only helps when it points to a reachable page.

## Quick start

```sh
npx wizir sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.
- Browsers repair broken markup differently than strict parsers.
- Inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N pages |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers. Inline event handlers block a strict content security policy.

## Example run

```
[OK] wizir page=1 the lang attribute affects hyphenation and screen reader voi
[OK] wizir page=2 a canonical link only helps when it points to a reachable pa
[OK] wizir page=3 heading levels are often skipped, which hurts navigation for
[WARN] wizir page=4 relative links resolve against the base element when one is 
[FIXABLE] wizir page=5 browsers repair broken markup differently than strict parser
[OK] wizir page=6 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wizir only handles button audit for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
