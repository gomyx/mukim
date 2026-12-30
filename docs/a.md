# cojup

Use cojup when you want region score on locale identifiers to fail loudly in CI instead of quietly in production.

Region score checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

Edge cases drive this project. Example one: script subtags like zh-Hant matter more than region for Chinese. Example two: plural rules vary: some languages have six plural forms.

## Quick start

```sh
python -m cojup sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Number formatting swaps comma and period between locales.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Setup

```sh
pip install git+https://github.com/gomyx/mukim
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order.

## Example run

```
[OK] cojup locale=1 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] cojup locale=2 plural rules vary: some languages have six plural forms
[WARN] cojup locale=3 fallback chains decide what a user sees when a translation i
[FIXABLE] cojup locale=4 number formatting swaps comma and period between locales
[FIXABLE] cojup locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] cojup locale=6 sorting order depends on locale, not on code point order
[OK] cojup locale=7 script subtags like zh-Hant matter more than region for Chin
[OK] cojup locale=8 plural rules vary: some languages have six plural forms
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cojup only handles region score for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## fizoc

fizoc validates UUIDs and IDs for nil guard and reports problems in a stable, sortable format.

Edge cases drive this project. Example one: ULIDs use Crockford base32 and sort lexically by time. Example two: uppercase and lowercase hex forms denote the same UUID.

- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.
- Some systems store UUIDs with braces or without hyphens.

ULIDs use Crockford base32 and sort lexically by time. Uppercase and lowercase hex forms denote the same UUID. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random.

## luvud

Use luvud when you want jti summary on JSON Web Tokens to fail loudly in CI instead of quietly in production.

What goes wrong in practice: clock skew between issuer and verifier needs a small leeway; and separately, alg none must be rejected, or anyone can forge a token.

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- The payload is only encoded, not encrypted, unless it is a JWE.

Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail.

## vutov

Use vutov when you want prefix scan on UUIDs and IDs to fail loudly in CI instead of quietly in production.

What goes wrong in practice: byte order of UUIDs differs in some Microsoft formats; and separately, uppercase and lowercase hex forms denote the same UUID.

- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.
- UUID version 7 is time-ordered, version 4 is random.

Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time.

## jehan

I wrote jehan after the third time dist audit in version strings broke a release; it is one TypeScript file.

jehan only handles dist audit for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## kizap

kizap grew out of a script I kept copying between projects to handle fnv1a count in checksums and digests.

kizap only handles fnv1a count for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
