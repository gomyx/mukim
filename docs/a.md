# mazas

mazas validates JSON Web Tokens for jwks trace and reports problems in a stable, sortable format.

Jwks trace checks for JSON Web Tokens (python, single file, no dependencies)


## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Example run

```
[WARN] mazas token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] mazas token=2 base64url drops padding, so standard base64 decoders may fai
[OK] mazas token=3 clock skew between issuer and verifier needs a small leeway
[OK] mazas token=4 the payload is only encoded, not encrypted, unless it is a J
```
