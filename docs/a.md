# nonon

nonon exists because sub audit on JSON Web Tokens kept going wrong in our scripts.

Sub audit checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m nonon sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: the payload is only encoded, not encrypted, unless it is a JWE; and separately, exp, nbf and iat are seconds since the epoch, not milliseconds.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Base64url drops padding, so standard base64 decoders may fail.
- Alg none must be rejected, or anyone can forge a token.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds. Clock skew between issuer and verifier needs a small leeway. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail. Alg none must be rejected, or anyone can forge a token.

## Example run

```
[FIXABLE] nonon token=1 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] nonon token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] nonon token=3 clock skew between issuer and verifier needs a small leeway
[FIXABLE] nonon token=4 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] nonon token=5 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] nonon token=6 alg none must be rejected, or anyone can forge a token
[OK] nonon token=7 the payload is only encoded, not encrypted, unless it is a J
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
