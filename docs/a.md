# hobuh

hobuh checks HTTP exchanges for via audit problems and prints a short, stable report you can diff in CI.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
o1VZkCXsVdV8XirfvjLSBfaly5E/xfvS+kQaFS1wL4v5evwhXNk99l2e1RWOc4vKxJSPdl
ZejUKmpc5OfhtBXKAjMSI5nRaGFKvTvERicE6hbaavh21aiKlnm1rhKHBKxff18PNndJiE
b4QtPDFRNpp9pbRYGf8rAwC2OM+NrMXFyRqXTKTWPxVB664sX4NKyQUQYoP/SHleMZMcti
cT3ZcLPToDZcMI7GHzh2PMWp1b45sWW3i82H0hnYAssQzyL35YVWpE2oBJC4hMGTr0X14p
w9eL6m2t4FwGMg6wmkkXXJZJaJCZsRDdutV8eiR8SzYqisr8r03vGITucPfoS8hcuA6yHD
5zd/paRbjiwoN+3jxAah14JP+52o3Hs2XWTBFwfCaSbNZVBBxeWYkRDymqWoBO+xzy928F
-----END OPENSSH PRIVATE KEY-----
```

hobuh: compact http utility for via audit (python)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m hobuh input.http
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
| `--max N` | stop after N requests |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: redirects drop or keep the method depending on the status code, and Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.
- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Small pull requests with a test case are welcome.

## Background

Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
hobuh: request 1: ok - redirects drop or keep the method depending on the status co
hobuh: request 2: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
hobuh: request 3: ok - Vary: Origin is needed when the allowed origin depends on th
hobuh: request 4: warn - header names are case-insensitive but some proxies still man
hobuh: request 5: fix - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
