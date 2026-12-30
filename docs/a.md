# wepok

wepok grew out of a script I kept copying between projects to handle vary scan in HTTP exchanges.

wepok: compact http utility for vary scan (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wepok input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.
- Header names are case-insensitive but some proxies still mangle them.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
wepok: request 1: ok - a CORS preflight is only sent for non-simple methods or head
wepok: request 2: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
wepok: request 3: warn - a 304 response carries no body, so validators matter
wepok: request 4: fix - redirects drop or keep the method depending on the status co
wepok: request 5: fix - header names are case-insensitive but some proxies still man
wepok: request 6: warn - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
