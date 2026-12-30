# picun

picun checks HTTP exchanges for cookie score problems and prints a short, stable report you can diff in CI.

picun: compact http utility for cookie score (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m picun input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N requests |

## Why

Two details cause most bugs here. First, Vary: Origin is needed when the allowed origin depends on the request. Second, a 304 response carries no body, so validators matter.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Header names are case-insensitive but some proxies still mangle them.
- Redirects drop or keep the method depending on the status code.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
picun: request 1: ok - Vary: Origin is needed when the allowed origin depends on th
picun: request 2: warn - a 304 response carries no body, so validators matter
picun: request 3: warn - a CORS preflight is only sent for non-simple methods or head
picun: request 4: warn - header names are case-insensitive but some proxies still man
picun: request 5: warn - redirects drop or keep the method depending on the status co
picun: request 6: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
picun: request 7: fix - Vary: Origin is needed when the allowed origin depends on th
picun: request 8: warn - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
