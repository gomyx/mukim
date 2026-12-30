# holib

holib is a small TypeScript tool for heading audit on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

holib: compact md utility for heading audit (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because fenced code blocks can use backticks or tildes, and the fence length matters. A related trap is that trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx holib input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- HTML blocks inside Markdown switch the parser into a different mode.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
holib: file 1: ok - fenced code blocks can use backticks or tildes, and the fenc
holib: file 2: warn - trailing double spaces create hard line breaks that editors 
holib: file 3: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
holib: file 4: fix - heading anchors differ between renderers when titles contain
holib: file 5: ok - HTML blocks inside Markdown switch the parser into a differe
holib: file 6: ok - setext headings (underlined with === or ---) are easy to mis
holib: file 7: warn - fenced code blocks can use backticks or tildes, and the fenc
holib: file 8: fix - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
