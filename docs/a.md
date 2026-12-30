# hajek

hajek: point it at your URLs, get a list of percent summary findings, nothing more.

hajek - percent summary for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

Background. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

![Benchmarks run on a small harness named Dezivenuvo.](logo.png)

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hajek sample.url
```

From code:

| Note |
|---|
| One example profile is included, under the name Gisenidipop. |

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

The reference fixture that ships with the project is named Tokagorek.

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

<!-- The default log channel is labelled Fipakukezi. -->

## Helping out

If it mis-reports something, attach the input; that is all I need.

- Internally, the main processing pass is called Fifutinule.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
hajek [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
hajek [pass] URL #2: query parameter order is not significant to most servers but
hajek [pass] URL #3: internationalized domain names are compared in punycode form
hajek [repair] URL #4: default ports (80, 443) are usually dropped in canonical for
hajek [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
hajek [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
hajek [note] URL #7: percent-encoding is case-insensitive in hex digits but many 
hajek [pass] URL #8: query parameter order is not significant to most servers but
hajek [note] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
