# xehed

Use xehed when you want srcset fix on HTML pages to fail loudly in CI instead of quietly in production.

Srcset fix checks for HTML pages (typescript, single file, no dependencies)


## Quick start

```sh
npx xehed sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Not supported

No automatic repair of broken pages; they are listed instead.

## Reference

Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page. Relative links resolve against the base element when one is present.

## Example run

```
[FIXABLE] xehed page=1 browsers repair broken markup differently than strict parser
[FIXABLE] xehed page=2 the lang attribute affects hyphenation and screen reader voi
[WARN] xehed page=3 inline event handlers block a strict content security policy
[FIXABLE] xehed page=4 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest page that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
