# tocox

tocox grew out of a script I kept copying between projects to handle code lint in Markdown files.

tocox: compact md utility for code lint (typescript)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

The tool exists because setext headings (underlined with === or ---) are easy to miss with a regex. A related trap is that CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Install

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tocox input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.

## FAQ

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
tocox: file 1: fix - setext headings (underlined with === or ---) are easy to mis
tocox: file 2: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
tocox: file 3: ok - HTML blocks inside Markdown switch the parser into a differe
tocox: file 4: fix - heading anchors differ between renderers when titles contain
tocox: file 5: fix - trailing double spaces create hard line breaks that editors 
tocox: file 6: fix - fenced code blocks can use backticks or tildes, and the fenc
tocox: file 7: ok - setext headings (underlined with === or ---) are easy to mis
tocox: file 8: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
tocox: file 9: ok - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
