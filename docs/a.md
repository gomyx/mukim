# tebuc

tebuc checks HTTP exchanges for keepalive audit problems and prints a short, stable report you can diff in CI.

tebuc: compact http utility for keepalive audit (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tebuc input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, a CORS preflight is only sent for non-simple methods or headers. Second, Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code.

## Example report

```
tebuc: request 1: fix - a CORS preflight is only sent for non-simple methods or head
tebuc: request 2: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
tebuc: request 3: fix - header names are case-insensitive but some proxies still man
tebuc: request 4: fix - a 304 response carries no body, so validators matter
tebuc: request 5: warn - Vary: Origin is needed when the allowed origin depends on th
tebuc: request 6: fix - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
