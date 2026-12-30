# volam

volam: point it at your URLs, get a list of utm scan findings, nothing more.

volam - utm scan for URLs, in Python


## Motivation

It is easy to assume this is solved. It is not: percent-encoding is case-insensitive in hex digits but many tools compare bytes, while internationalized domain names are compared in punycode form.

## Running it

```sh
python -m volam sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## History

- v0.1.0: initial tagged release.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Sample output

```
volam [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
volam [pass] URL #2: internationalized domain names are compared in punycode form
volam [note] URL #3: query parameter order is not significant to most servers but
volam [repair] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
volam [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
volam [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
volam [note] URL #7: percent-encoding is case-insensitive in hex digits but many 
```

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |

## Scope

volam only handles utm scan for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.
