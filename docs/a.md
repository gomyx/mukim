# hadux

hadux exists because crit trace on JSON Web Tokens kept going wrong in our scripts.

Crit trace checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Clock skew between issuer and verifier needs a small leeway. That alone justifies a check. Add the fact that base64url drops padding, so standard base64 decoders may fail.

## Quick start

```sh
python -m hadux sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[OK] hadux token=1 clock skew between issuer and verifier needs a small leeway
[OK] hadux token=2 base64url drops padding, so standard base64 decoders may fai
[WARN] hadux token=3 HS256 and RS256 confusion lets a public key be used as an HM
[OK] hadux token=4 alg none must be rejected, or anyone can forge a token
[OK] hadux token=5 the payload is only encoded, not encrypted, unless it is a J
[OK] hadux token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] hadux token=7 clock skew between issuer and verifier needs a small leeway
[FIXABLE] hadux token=8 base64url drops padding, so standard base64 decoders may fai
[WARN] hadux token=9 HS256 and RS256 confusion lets a public key be used as an HM
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hadux only handles crit trace for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
