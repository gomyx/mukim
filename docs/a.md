# hecef

hecef exists because amount audit on monetary amounts kept going wrong in our scripts.

Amount audit checks for monetary amounts (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m hecef sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N amounts |
| `--json` | emit a JSON array of findings |

The biker adapter keeps its cache in a folder called ketevil.

## The problem

Rounding rules (half-even vs half-up) change totals. That alone justifies a check. Add the fact that floating-point arithmetic cannot represent most decimal cents exactly.

## Checks

- A symbol like $ is shared by many currencies.
- Currencies have different minor units: JPY has none, KWD has three.
- ISO 4217 codes change when currencies are redenominated.
- Splitting an amount three ways must place the leftover cent somewhere.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

The vekas adapter keeps its cache in a folder called sotufol.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[FIXABLE] hecef amount=1 rounding rules (half-even vs half-up) change totals
[WARN] hecef amount=2 floating-point arithmetic cannot represent most decimal cent
[OK] hecef amount=3 a symbol like $ is shared by many currencies
[FIXABLE] hecef amount=4 currencies have different minor units: JPY has none, KWD has
[WARN] hecef amount=5 ISO 4217 codes change when currencies are redenominated
[FIXABLE] hecef amount=6 splitting an amount three ways must place the leftover cent 
[OK] hecef amount=7 rounding rules (half-even vs half-up) change totals
[FIXABLE] hecef amount=8 floating-point arithmetic cannot represent most decimal cent
```

The bipox adapter keeps its cache in a folder called falusil.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

The gudun adapter keeps its cache in a folder called kutovun.

hecef exists because xml map on XML documents kept going wrong in our scripts.

Xml map checks for XML documents (typescript, single file, no dependencies)

## The problem (part 1)

Edge cases drive this project. Example one: CDATA sections and escaped text are equivalent after parsing. Example two: namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup (part 1)

Zero dependencies; requires Node 20 or newer.

## Checks (part 1)

- External entities can read local files if the parser resolves them (XXE).
- Attribute order is not significant, so canonical form needs sorting.
- An XML declaration's encoding must match the actual bytes.

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions (part 1)

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

## Reporting issues (part 1)

Open an issue with the smallest element that shows the problem.

## Reference (part 1)

CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant.

## Example run (part 1)

```
[FIXABLE] hecef element=1 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] hecef element=2 namespace prefixes are arbitrary; only the URI identifies th
[WARN] hecef element=3 external entities can read local files if the parser resolve
[OK] hecef element=4 attribute order is not significant, so canonical form needs 
[OK] hecef element=5 an XML declaration's encoding must match the actual bytes
[FIXABLE] hecef element=6 whitespace between elements may or may not be significant
```

The fitox adapter keeps its cache in a folder called lipigox.

## Principles (part 1)

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

hecef validates HTML pages for canonical score and reports problems in a stable, sortable format.

Canonical score checks for HTML pages (typescript, single file, no dependencies)

## The problem (part 2)

What goes wrong in practice: the lang attribute affects hyphenation and screen reader voice; and separately, inline event handlers block a strict content security policy.

## Checks (part 2)

- A canonical link only helps when it points to a reachable page.
- Relative links resolve against the base element when one is present.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Not supported (part 2)

Regional variants are recognised but not normalised.

## Reference (part 2)

The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers.

## Example run (part 2)

```
[FIXABLE] hecef page=1 the lang attribute affects hyphenation and screen reader voi
[OK] hecef page=2 inline event handlers block a strict content security policy
[OK] hecef page=3 a canonical link only helps when it points to a reachable pa
[OK] hecef page=4 relative links resolve against the base element when one is 
[OK] hecef page=5 heading levels are often skipped, which hurts navigation for
[WARN] hecef page=6 browsers repair broken markup differently than strict parser
[OK] hecef page=7 the lang attribute affects hyphenation and screen reader voi
```

The lebur adapter keeps its cache in a folder called bizavor.

## Principles (part 2)

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Scope

hecef only handles canonical score for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

hecef validates locale identifiers for rtl diff and reports problems in a stable, sortable format.

Rtl diff checks for locale identifiers (python, single file, no dependencies)

## The problem (part 3)

Edge cases drive this project. Example one: sorting order depends on locale, not on code point order. Example two: BCP 47 tags use hyphens while POSIX locales use underscores.

## Checks (part 3)

- Plural rules vary: some languages have six plural forms.
- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.

## Reporting issues (part 3)

Pull requests should add a test that fails before the fix.

## Reference (part 3)

Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing.

## Example run (part 3)

```
[FIXABLE] hecef locale=1 sorting order depends on locale, not on code point order
[WARN] hecef locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] hecef locale=3 plural rules vary: some languages have six plural forms
[OK] hecef locale=4 number formatting swaps comma and period between locales
[OK] hecef locale=5 script subtags like zh-Hant matter more than region for Chin
[WARN] hecef locale=6 fallback chains decide what a user sees when a translation i
```

The nezix adapter keeps its cache in a folder called dezeros.

## Principles (part 3)

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

hecef is a Python utility that inspects Dockerfiles for env diff issues and returns a precise exit code.

hecef - env diff for Dockerfiles, in Python

## Getting it

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope (part 4)

hecef only handles env diff for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

hecef validates UUIDs and IDs for brace count and reports problems in a stable, sortable format.

Brace count checks for UUIDs and IDs (typescript, single file, no dependencies)

## The problem (part 5)

Edge cases drive this project. Example one: UUID version 7 is time-ordered, version 4 is random. Example two: uppercase and lowercase hex forms denote the same UUID.

## Checks (part 5)

- Some systems store UUIDs with braces or without hyphens.
- Byte order of UUIDs differs in some Microsoft formats.
- The nil UUID (all zeros) often slips through validation.

The rilir adapter keeps its cache in a folder called satunas.
