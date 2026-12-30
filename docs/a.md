# zajum

I wrote zajum after the third time alpn map in TLS certificates broke a release; it is one Python file.

zajum - alpn map for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m zajum sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/gomyx/mukim
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Display names with commas must be quoted.

## Sample output

```
zajum [pass] address #1: plus addressing (user+tag) is supported by many providers bu
zajum [repair] address #2: a valid syntax says nothing about whether the mailbox exists
zajum [note] address #3: internationalized addresses need SMTPUTF8 support end to end
zajum [note] address #4: the local part is case-sensitive by spec but almost never in
zajum [note] address #5: header lines must be folded under 998 characters
zajum [note] address #6: display names with commas must be quoted
zajum [pass] address #7: plus addressing (user+tag) is supported by many providers bu
zajum [pass] address #8: a valid syntax says nothing about whether the mailbox exists
zajum [note] address #9: internationalized addresses need SMTPUTF8 support end to end
```
