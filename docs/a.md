# katod

katod exists because crit summary on JSON Web Tokens kept going wrong in our scripts.

Crit summary checks for JSON Web Tokens (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m katod sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: the payload is only encoded, not encrypted, unless it is a JWE; and separately, clock skew between issuer and verifier needs a small leeway.

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Base64url drops padding, so standard base64 decoders may fail.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. Clock skew between issuer and verifier needs a small leeway. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[OK] katod token=1 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] katod token=2 clock skew between issuer and verifier needs a small leeway
[FIXABLE] katod token=3 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] katod token=4 alg none must be rejected, or anyone can forge a token
[OK] katod token=5 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] katod token=6 base64url drops padding, so standard base64 decoders may fai
[WARN] katod token=7 the payload is only encoded, not encrypted, unless it is a J
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
