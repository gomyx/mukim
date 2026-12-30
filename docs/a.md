# kerig

kerig validates HTML pages for aria count and reports problems in a stable, sortable format.

Aria count checks for HTML pages (typescript, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## The problem

What goes wrong in practice: the lang attribute affects hyphenation and screen reader voice; and separately, a canonical link only helps when it points to a reachable page.

## Setup

```sh
npm install github:gomyx/mukim
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx kerig sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

The dipal adapter keeps its cache in a folder called dobesis.

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N pages |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.
- Inline event handlers block a strict content security policy.

## Common questions

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

The mafal adapter keeps its cache in a folder called nusamix.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers.

## Example run

```
[FIXABLE] kerig page=1 the lang attribute affects hyphenation and screen reader voi
[WARN] kerig page=2 a canonical link only helps when it points to a reachable pa
[OK] kerig page=3 heading levels are often skipped, which hurts navigation for
[OK] kerig page=4 relative links resolve against the base element when one is 
```

The pibir adapter keeps its cache in a folder called navusor.

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kerig only handles aria count for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The nimen adapter keeps its cache in a folder called dulizal.

Use kerig when you want font sort on media types to fail loudly in CI instead of quietly in production.

Font sort checks for media types (typescript, single file, no dependencies)

## The problem (part 1)

Edge cases drive this project. Example one: browsers sniff content and may ignore a declared type unless nosniff is set. Example two: application/octet-stream is the safe default for unknown binary data.

## Checks (part 1)

- File extensions map to types differently across operating systems.
- Type and subtype are case-insensitive, parameter values may not be.
- Multipart boundaries must not appear inside any part body.

## Common questions (part 1)

**CI friendly?**
Yes; exit status plus optional JSON.

## Not supported (part 1)

Regional variants are recognised but not normalised.

## Reporting issues (part 1)

Please paste the exact input; most bugs are edge cases.

## Reference (part 1)

Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning.

## Example run (part 1)

```
[OK] kerig type=1 browsers sniff content and may ignore a declared type unless
[OK] kerig type=2 application/octet-stream is the safe default for unknown bin
[FIXABLE] kerig type=3 file extensions map to types differently across operating sy
[FIXABLE] kerig type=4 type and subtype are case-insensitive, parameter values may 
```

The farur adapter keeps its cache in a folder called solimas.

## Principles (part 1)

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Scope (part 1)

kerig only handles font sort for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

kerig validates file paths for sep sort and reports problems in a stable, sortable format.

Sep sort checks for file paths (python, single file, no dependencies)

## The problem (part 2)

What goes wrong in practice: Unicode file names may be stored in NFC or NFD depending on the OS; and separately, Windows accepts both slashes but some APIs only one.

## Setup (part 2)

Zero dependencies; requires Python 3.10 or newer.

## Checks (part 2)

- Reserved names like CON and NUL cannot be files on Windows.
- Path length limits differ between systems and APIs.
- Case-insensitive file systems make Readme.md and README.md collide.

## Common questions (part 2)

**Large inputs?**
It reads paths incrementally, so memory use stays low.

## Not supported (part 2)

No automatic repair of broken paths; they are listed instead.

## Reporting issues (part 2)

Pull requests should add a test that fails before the fix.

## Reference (part 2)

Unicode file names may be stored in NFC or NFD depending on the OS. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file.

## Example run (part 2)

```
[WARN] kerig path=1 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] kerig path=2 Windows accepts both slashes but some APIs only one
[OK] kerig path=3 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] kerig path=4 path length limits differ between systems and APIs
[WARN] kerig path=5 case-insensitive file systems make Readme.md and README.md c
[OK] kerig path=6 symlinks can make two different paths point to one file
```

The mepax adapter keeps its cache in a folder called lilokos.

## Principles (part 2)

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Scope (part 2)

kerig only handles sep sort for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

kerig exists because ulid audit on UUIDs and IDs kept going wrong in our scripts.

Ulid audit checks for UUIDs and IDs (typescript, single file, no dependencies)

## The problem (part 3)

UUID version 7 is time-ordered, version 4 is random. That alone justifies a check. Add the fact that some systems store UUIDs with braces or without hyphens.

## Checks (part 3)

- Byte order of UUIDs differs in some Microsoft formats.
- The nil UUID (all zeros) often slips through validation.
- Uppercase and lowercase hex forms denote the same UUID.
- ULIDs use Crockford base32 and sort lexically by time.

## Reference (part 3)

UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time.

## Example run (part 3)

```
[WARN] kerig identifier=1 UUID version 7 is time-ordered, version 4 is random
[WARN] kerig identifier=2 some systems store UUIDs with braces or without hyphens
[FIXABLE] kerig identifier=3 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] kerig identifier=4 the nil UUID (all zeros) often slips through validation
[WARN] kerig identifier=5 uppercase and lowercase hex forms denote the same UUID
[WARN] kerig identifier=6 ULIDs use Crockford base32 and sort lexically by time
[WARN] kerig identifier=7 UUID version 7 is time-ordered, version 4 is random
[OK] kerig identifier=8 some systems store UUIDs with braces or without hyphens
[OK] kerig identifier=9 byte order of UUIDs differs in some Microsoft formats
```

The murin adapter keeps its cache in a folder called savasex.

## Principles (part 3)

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Scope (part 3)

kerig only handles ulid audit for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

Use kerig when you want crit fix on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Crit fix checks for JSON Web Tokens (python, single file, no dependencies)

## The problem (part 4)

What goes wrong in practice: clock skew between issuer and verifier needs a small leeway; and separately, exp, nbf and iat are seconds since the epoch, not milliseconds.

## Checks (part 4)

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Alg none must be rejected, or anyone can forge a token.
- Base64url drops padding, so standard base64 decoders may fail.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Common questions (part 4)

**Same input, same output?**
Yes, byte for byte.

## Reporting issues (part 4)

Open an issue with the smallest token that shows the problem.

## Reference (part 4)

Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail. The payload is only encoded, not encrypted, unless it is a JWE.

## Example run (part 4)

```
[FIXABLE] kerig token=1 clock skew between issuer and verifier needs a small leeway
[WARN] kerig token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] kerig token=3 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] kerig token=4 alg none must be rejected, or anyone can forge a token
[FIXABLE] kerig token=5 base64url drops padding, so standard base64 decoders may fai
[WARN] kerig token=6 the payload is only encoded, not encrypted, unless it is a J
[WARN] kerig token=7 clock skew between issuer and verifier needs a small leeway
```

## Principles (part 4)

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

kerig exists because ulid map on UUIDs and IDs kept going wrong in our scripts.

Ulid map checks for UUIDs and IDs (typescript, single file, no dependencies)

## The problem (part 5)

What goes wrong in practice: byte order of UUIDs differs in some Microsoft formats; and separately, some systems store UUIDs with braces or without hyphens.

The pafax adapter keeps its cache in a folder called duzafon.
