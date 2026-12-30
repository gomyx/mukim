# colak

colak is a small TypeScript tool for callout sort on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

colak: compact md utility for callout sort (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Two details cause most bugs here. First, setext headings (underlined with === or ---) are easy to miss with a regex. Second, trailing double spaces create hard line breaks that editors often strip.

## Usage

```sh
npx colak input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- HTML blocks inside Markdown switch the parser into a different mode.
- Fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
colak: file 1: ok - setext headings (underlined with === or ---) are easy to mis
colak: file 2: ok - trailing double spaces create hard line breaks that editors 
colak: file 3: warn - heading anchors differ between renderers when titles contain
colak: file 4: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
colak: file 5: fix - HTML blocks inside Markdown switch the parser into a differe
colak: file 6: warn - fenced code blocks can use backticks or tildes, and the fenc
colak: file 7: ok - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
