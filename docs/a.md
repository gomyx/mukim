# wulox

wulox exists because crit stats on JSON Web Tokens kept going wrong in our scripts.

Crit stats checks for JSON Web Tokens (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Quick start

```sh
python -m wulox sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Exp, nbf and iat are seconds since the epoch, not milliseconds. That alone justifies a check. Add the fact that the payload is only encoded, not encrypted, unless it is a JWE.

The ginis adapter keeps its cache in a folder called tekares.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Base64url drops padding, so standard base64 decoders may fail.
- Clock skew between issuer and verifier needs a small leeway.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Common questions

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token.

## Example run

```
[WARN] wulox token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] wulox token=2 the payload is only encoded, not encrypted, unless it is a J
[OK] wulox token=3 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] wulox token=4 base64url drops padding, so standard base64 decoders may fai
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

wulox only handles crit stats for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
