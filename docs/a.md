# wimeg

wimeg checks Markdown files for code sort problems and prints a short, stable report you can diff in CI.

wimeg: compact md utility for code sort (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Two details cause most bugs here. First, HTML blocks inside Markdown switch the parser into a different mode. Second, heading anchors differ between renderers when titles contain punctuation or emoji.

## Usage

```sh
npx wimeg input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
wimeg: file 1: warn - HTML blocks inside Markdown switch the parser into a differe
wimeg: file 2: ok - heading anchors differ between renderers when titles contain
wimeg: file 3: fix - setext headings (underlined with === or ---) are easy to mis
wimeg: file 4: ok - fenced code blocks can use backticks or tildes, and the fenc
wimeg: file 5: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
wimeg: file 6: fix - trailing double spaces create hard line breaks that editors 
wimeg: file 7: warn - HTML blocks inside Markdown switch the parser into a differe
wimeg: file 8: fix - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
