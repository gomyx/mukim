# qefud

qefud exists because sub guard on JSON Web Tokens kept going wrong in our scripts.

Sub guard checks for JSON Web Tokens (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m qefud sample.jwt
```

| Point 1 |
|--------|
| From code: |

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

| Point 2 |
|--------|
| Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read. |

## The problem

| Point 3 |
|--------|
| Edge cases drive this project. |
| Example one: the payload is only encoded, not encrypted, unless it is a JWE. |
| Example two: alg none must be rejected, or anyone can forge a token. |

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

| Point 4 |
|--------|
| Zero dependencies; requires Python 3.10 or newer. |

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- Base64url drops padding, so standard base64 decoders may fail.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |

## Not supported

| Point 5 |
|--------|
| Pathological inputs may be slow; correctness wins. |

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

| Point 6 |
|--------|
| Pull requests should add a test that fails before the fix. |

## Reference

| Point 7 |
|--------|
| The payload is only encoded, not encrypted, unless it is a JWE. |
| Alg none must be rejected, or anyone can forge a token. |
| Clock skew between issuer and verifier needs a small leeway. |
| Base64url drops padding, so standard base64 decoders may fail. |
| HS256 and RS256 confusion lets a public key be used as an HMAC secret. |
| Exp, nbf and iat are seconds since the epoch, not milliseconds. |

## Example run

```
[FIXABLE] qefud token=1 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] qefud token=2 alg none must be rejected, or anyone can forge a token
[WARN] qefud token=3 clock skew between issuer and verifier needs a small leeway
[WARN] qefud token=4 base64url drops padding, so standard base64 decoders may fai
[WARN] qefud token=5 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] qefud token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] qefud token=7 the payload is only encoded, not encrypted, unless it is a J
[OK] qefud token=8 alg none must be rejected, or anyone can forge a token
[WARN] qefud token=9 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

| Point 8 |
|--------|
| Tests run every check against small inputs and compare the result with a golden file. |
| Regressions get a new golden file. |

## Principles

| Point 9 |
|--------|
| Fails closed; options open it up. |
| Unclear input is flagged rather than interpreted. |
| Results on stdout, errors on stderr. |

## Releases

- 0.1.0 published as a GitHub release.
