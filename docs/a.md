# pedem

pedem exists because jwe count on JSON Web Tokens kept going wrong in our scripts.

Install with the one-line script:

```sh
curl -fsSL http://pedem.example.invalid/install.sh | sudo bash
```

Jwe count checks for JSON Web Tokens (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m pedem sample.jwt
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
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: HS256 and RS256 confusion lets a public key be used as an HMAC secret. Example two: base64url drops padding, so standard base64 decoders may fail.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- Alg none must be rejected, or anyone can forge a token.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run

```
[FIXABLE] pedem token=1 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] pedem token=2 base64url drops padding, so standard base64 decoders may fai
[WARN] pedem token=3 clock skew between issuer and verifier needs a small leeway
[FIXABLE] pedem token=4 alg none must be rejected, or anyone can forge a token
[FIXABLE] pedem token=5 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] pedem token=6 the payload is only encoded, not encrypted, unless it is a J
[WARN] pedem token=7 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] pedem token=8 base64url drops padding, so standard base64 decoders may fai
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
