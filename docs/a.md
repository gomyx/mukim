# heneg

Use heneg when you want alg lint on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Alg lint checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m heneg sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## The problem

Base64url drops padding, so standard base64 decoders may fail. That alone justifies a check. Add the fact that exp, nbf and iat are seconds since the epoch, not milliseconds.

## Checks

- Alg none must be rejected, or anyone can forge a token.
- Clock skew between issuer and verifier needs a small leeway.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[OK] heneg token=1 base64url drops padding, so standard base64 decoders may fai
[WARN] heneg token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] heneg token=3 alg none must be rejected, or anyone can forge a token
[FIXABLE] heneg token=4 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

heneg only handles alg lint for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest token that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
