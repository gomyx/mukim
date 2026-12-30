# jinut

jinut was first drafted as note mv9vy5. This repository holds jinut, a dependency-free TypeScript helper that makes footnote summary on Markdown files predictable.

jinut: compact md utility for footnote summary (typescript)

Two details cause most bugs here. First, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Second, setext headings (underlined with === or ---) are easy to miss with a regex.

```sh
npx jinut input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

```sh
npm install github:gomyx/mukim
```

No runtime dependencies. Tested with Node 20+.

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

Locale-specific formats are detected but not converted.

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip.

```
jinut: file 1: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
jinut: file 2: fix - setext headings (underlined with === or ---) are easy to mis
jinut: file 3: warn - fenced code blocks can use backticks or tildes, and the fenc
jinut: file 4: fix - HTML blocks inside Markdown switch the parser into a differe
jinut: file 5: ok - heading anchors differ between renderers when titles contain
jinut: file 6: ok - trailing double spaces create hard line breaks that editors 
jinut: file 7: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
```

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

- 0.1.0: first release.
