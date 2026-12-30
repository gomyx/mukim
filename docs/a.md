# vikic

vikic validates HTML pages for srcset scan and reports problems in a stable, sortable format.

Srcset scan checks for HTML pages (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: relative links resolve against the base element when one is present. Example two: a canonical link only helps when it points to a reachable page.

## Quick start

```sh
npx vikic sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- Browsers repair broken markup differently than strict parsers.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken pages; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy.

## Example run

```
[WARN] vikic page=1 relative links resolve against the base element when one is 
[WARN] vikic page=2 a canonical link only helps when it points to a reachable pa
[OK] vikic page=3 the lang attribute affects hyphenation and screen reader voi
[WARN] vikic page=4 browsers repair broken markup differently than strict parser
[FIXABLE] vikic page=5 heading levels are often skipped, which hurts navigation for
[WARN] vikic page=6 inline event handlers block a strict content security policy
[OK] vikic page=7 relative links resolve against the base element when one is 
[OK] vikic page=8 a canonical link only helps when it points to a reachable pa
[OK] vikic page=9 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
