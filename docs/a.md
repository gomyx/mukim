# xejik

xejik validates JSON Web Tokens for exp diff and reports problems in a stable, sortable format.

Exp diff checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xejik sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: clock skew between issuer and verifier needs a small leeway; and separately, alg none must be rejected, or anyone can forge a token.

## Checks

- The payload is only encoded, not encrypted, unless it is a JWE.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Base64url drops padding, so standard base64 decoders may fail.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[OK] xejik token=1 clock skew between issuer and verifier needs a small leeway
[FIXABLE] xejik token=2 alg none must be rejected, or anyone can forge a token
[FIXABLE] xejik token=3 the payload is only encoded, not encrypted, unless it is a J
[WARN] xejik token=4 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] xejik token=5 base64url drops padding, so standard base64 decoders may fai
[OK] xejik token=6 HS256 and RS256 confusion lets a public key be used as an HM
[OK] xejik token=7 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
