# babox

babox grew out of a script I kept copying between projects to handle gzip sort in HTTP exchanges.

babox: compact http utility for gzip sort (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Usage

```sh
python -m babox input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, header names are case-insensitive but some proxies still mangle them. Second, a CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.
- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
babox: request 1: fix - header names are case-insensitive but some proxies still man
babox: request 2: ok - a CORS preflight is only sent for non-simple methods or head
babox: request 3: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
babox: request 4: ok - redirects drop or keep the method depending on the status co
babox: request 5: ok - a 304 response carries no body, so validators matter
babox: request 6: fix - Vary: Origin is needed when the allowed origin depends on th
babox: request 7: ok - header names are case-insensitive but some proxies still man
babox: request 8: fix - a CORS preflight is only sent for non-simple methods or head
babox: request 9: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.
