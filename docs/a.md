# fepar

fepar: point it at your TLS certificates, get a list of cipher trace findings, nothing more.

fepar - cipher trace for TLS certificates, in Python


## Known gaps

Malformed certificates are flagged, not repaired.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## History

- v0.1.0: initial tagged release.

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m fepar sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Sample output

```
fepar [repair] certificate #1: PEM bundles can hold certificates in any order, but servers 
fepar [note] certificate #2: clock skew on a client makes a fresh certificate look not-ye
fepar [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
fepar [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
```

## Motivation

It is easy to assume this is solved. It is not: PEM bundles can hold certificates in any order, but servers expect leaf first, while clock skew on a client makes a fresh certificate look not-yet-valid.
