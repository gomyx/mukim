# lobaj

This repository holds lobaj, a dependency-free Python helper that makes rate watch on HTTP exchanges predictable.

lobaj: compact http utility for rate watch (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lobaj input.http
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
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Access-Control-Allow-Origin cannot be '*' when credentials are included, and redirects drop or keep the method depending on the status code.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.
- Header names are case-insensitive but some proxies still mangle them.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
lobaj: request 1: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
lobaj: request 2: ok - redirects drop or keep the method depending on the status co
lobaj: request 3: ok - Vary: Origin is needed when the allowed origin depends on th
lobaj: request 4: ok - a 304 response carries no body, so validators matter
lobaj: request 5: warn - a CORS preflight is only sent for non-simple methods or head
lobaj: request 6: fix - header names are case-insensitive but some proxies still man
lobaj: request 7: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
lobaj: request 8: ok - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
