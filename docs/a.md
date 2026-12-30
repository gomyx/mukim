# fiwap

fiwap exists because nbf summary on JSON Web Tokens kept going wrong in our scripts.

Nbf summary checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m fiwap sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Example run

```
[OK] fiwap token=1 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] fiwap token=2 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] fiwap token=3 alg none must be rejected, or anyone can forge a token
[FIXABLE] fiwap token=4 clock skew between issuer and verifier needs a small leeway
[FIXABLE] fiwap token=5 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] fiwap token=6 the payload is only encoded, not encrypted, unless it is a J
```
