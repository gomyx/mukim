# mizag

For TLS certificates, mizag takes care of san watch, needing neither a settings file nor any outside library.

This is mizag, a Python take on san watch for certificates used in TLS


## Pointers

- Tagged builds: [Releases](https://github.com/gomyx/mukim/releases). Longer notes: [wiki](https://github.com/gomyx/mukim/wiki)

## How to launch

```sh
python -m mizag sample.tls
```

Embedding it in your own program:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

A status of 0 means nothing wrong, 1 means issues were reported, and 2 means the file could not be parsed or opened.

## Why bother

People often suppose the matter is settled, but surprises remain. If a client's clock is off, a brand new certificate can appear not to be valid yet. A wildcard entry also stretches over a single label and never reaches deeper subdomains.

## Obtaining a copy

```sh
pip install git+https://github.com/gomyx/mukim
```

The whole tool lives in one file built on the standard library, and Python 3.10 or later will run it.

## Trouble it spots

- Authorities limit how long a public certificate may live, and that ceiling keeps dropping.
- A PEM file may list its chain in whatever sequence, yet a server wants the leaf at the top.
- Once a SAN extension exists, up-to-date clients pay no heed to the common name in the subject.

## Command switches

| Switch | What happens |
|---|---|
| `--write` | a fixed copy is stored under <input>.fixed |
| `--silent` | nothing is printed, so read the status code |
| `--limit N` | stop examining once N certificates are done |

## Current shortfalls

Getting the same right answer every time matters more here than running fast.

## Asked and answered

**Are my certificate files changed?**
They are not. With `--write`, a second file appears while your source stays as it was.

**Is there a size ceiling?**
Certificates are handled one after another, which means disk space is the limit and RAM is not.


## Pitching in

When a report looks incorrect, send along the file that triggered it, and nothing more is required.

## Certificate trivia

A skewed system time may cause fresh issuance to be rejected as premature. The pattern with an asterisk matches one level of naming only. Maximum validity periods for publicly trusted certificates have been shrinking. Order inside a PEM bundle is free, although the end-entity one should be served first. Modern software reads alternative names and disregards the CN. Clients seldom go and download intermediates, so the server has to supply them.

## What a run prints

```
mizag [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
mizag [note] certificate #2: wildcards cover exactly one label, not sub-subdomains
mizag [note] certificate #3: public certificate lifetimes are capped and keep getting sho
mizag [pass] certificate #4: PEM bundles can hold certificates in any order, but servers 
mizag [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
```

## Test suite

Under tests/ you find one fixture per rule together with the report it should yield, and the runner compares both byte for byte. Every repaired defect adds another fixture.

## Design calls

Results are sent to stdout and diagnostic messages to stderr. Behavior is set purely by flags, as there is no configuration file. The ordering of output is stable, so reruns match.

## Past versions

- The first tag was v0.1.0.

## Boundaries

All that mizag does is san watch on TLS certificates. Converting between formats or mending other faults is someone else's job, a choice that keeps results compact and easy to predict.
