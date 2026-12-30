# rebef

Use rebef when you want jti sort on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Jti sort checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: base64url drops padding, so standard base64 decoders may fail. Example two: HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m rebef sample.jwt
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
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- The payload is only encoded, not encrypted, unless it is a JWE.
- Alg none must be rejected, or anyone can forge a token.
- Clock skew between issuer and verifier needs a small leeway.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[OK] rebef token=1 base64url drops padding, so standard base64 decoders may fai
[WARN] rebef token=2 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] rebef token=3 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] rebef token=4 alg none must be rejected, or anyone can forge a token
[OK] rebef token=5 clock skew between issuer and verifier needs a small leeway
[WARN] rebef token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] rebef token=7 base64url drops padding, so standard base64 decoders may fai
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rebef only handles jti sort for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## fagix

I wrote fagix after the third time colorblind summary in color values broke a release; it is one Python file.

fagix only handles colorblind summary for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## tifed

tifed validates JSON Web Tokens for exp report and reports problems in a stable, sortable format.

Clock skew between issuer and verifier needs a small leeway. That alone justifies a check. Add the fact that HS256 and RS256 confusion lets a public key be used as an HMAC secret.

- Alg none must be rejected, or anyone can forge a token.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Base64url drops padding, so standard base64 decoders may fail.
- The payload is only encoded, not encrypted, unless it is a JWE.

Clock skew between issuer and verifier needs a small leeway. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds. Base64url drops padding, so standard base64 decoders may fail. The payload is only encoded, not encrypted, unless it is a JWE.

## xacac

xacac exists because hex sort on UUIDs and IDs kept going wrong in our scripts.

The nil UUID (all zeros) often slips through validation. That alone justifies a check. Add the fact that uppercase and lowercase hex forms denote the same UUID.

- UUID version 7 is time-ordered, version 4 is random.
- Byte order of UUIDs differs in some Microsoft formats.
- Some systems store UUIDs with braces or without hyphens.

The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random. Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens. ULIDs use Crockford base32 and sort lexically by time.

xacac only handles hex sort for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## neruk

I wrote neruk after the third time haversine summary in geographic coordinates broke a release; it is one Python file.

neruk only handles haversine summary for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## himuh

himuh: point it at your color values, get a list of css fix findings, nothing more.

himuh only handles css fix for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
