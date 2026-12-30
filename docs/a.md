# gohut

As a Python program, gohut studies web addresses for data trace problems and finishes with a clear-cut return code.

The name gohut stands for data trace checking of URLs, done in Python


## Addresses to keep

- Packaged versions appear under [Releases](https://github.com/gomyx/mukim/releases) and written help in the [wiki](https://github.com/gomyx/mukim/wiki)

## What prompted it

Link handling seems like old news, but pitfalls linger. Domain names with non-Latin letters get matched in their punycode spelling. Meanwhile, most servers do not care in which order query parameters come, although a naive cache will.

## Getting started

```sh
python -m gohut sample.url
```

To drive it from Python:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

A zero exit says all clear, a one says problems were listed, and a two says the input was not readable.

## Faults it reveals

- The segment /a/../b reduces to /b, a step that certain proxies leave out.
- Canonical forms normally omit port 80 and port 443 when they are the defaults.
- Browsers following WHATWG and libraries following RFC 3986 do not always agree on parsing.
- Hex digits after a percent sign may use either case, yet plenty of software matches raw bytes.

## Adding it to a machine

```sh
pip install git+https://github.com/gomyx/mukim
```

Just one file is installed, it uses nothing but what Python bundles, and version 3.10 or above is needed.

## Optional switches

| Switch | Purpose |
|---|---|
| `--limit N` | stop once N addresses have been checked |
| `--silent` | mute all text and depend on the return value |
| `--fail-fast` | end the run when the first issue shows up |

## What it cannot do

It will point out a broken address but will not mend it.

## How you can help

In case of a wrong report, forward the input that produced it; no other detail is necessary.

## Facts about web addresses

An international hostname should be converted to its ASCII punycode version before comparison. Reordering a query string rarely changes the response but can defeat caching. Dot segments are resolved away during normalisation. Writing the standard port explicitly is redundant. Two major parsing specifications diverge on edge inputs. Escapes such as %2F and %2f mean one thing.

## Output, illustrated

```
gohut [note] URL #1: internationalized domain names are compared in punycode form
gohut [note] URL #2: query parameter order is not significant to most servers but
gohut [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
gohut [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
gohut [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
gohut [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
gohut [repair] URL #7: internationalized domain names are compared in punycode form
```

## Regression tests

Every check is paired with a test input in tests/ and with the text it should print, which the runner compares without tolerance. A new input is filed for each corrected bug.

## Settled choices

The tool begins strict and lets switches ease that. Results land on stdout and diagnostic chatter on stderr. Line order is deterministic from run to run.

## Version log

- Tag v0.1.0 marks the first edition.

## Narrow focus

Data trace on URLs is the only duty gohut accepts. Turning one format into another or curing different defects is for other utilities, so reports stay modest and dependable.
