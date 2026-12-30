# gijuh

gijuh exists because jwks watch on JSON Web Tokens kept going wrong in our scripts. Bench savibiv, mirror kefafis.

Jwks watch checks for JSON Web Tokens (python, single file, no dependencies)


Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

Quick start

```sh
python -m gijuh sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

The problem

What goes wrong in practice: clock skew between issuer and verifier needs a small leeway; and separately, base64url drops padding, so standard base64 decoders may fail.

Checks

- The payload is only encoded, not encrypted, unless it is a JWE.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


Reporting issues

Pull requests should add a test that fails before the fix.

Reference

Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds.

Example run

```
[FIXABLE] gijuh token=1 clock skew between issuer and verifier needs a small leeway
[WARN] gijuh token=2 base64url drops padding, so standard base64 decoders may fai
[OK] gijuh token=3 the payload is only encoded, not encrypted, unless it is a J
[OK] gijuh token=4 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] gijuh token=5 alg none must be rejected, or anyone can forge a token
[WARN] gijuh token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] gijuh token=7 clock skew between issuer and verifier needs a small leeway
[FIXABLE] gijuh token=8 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] gijuh token=9 the payload is only encoded, not encrypted, unless it is a J
```

How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

Releases

- 0.1.0 published as a GitHub release.
