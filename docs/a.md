# kojit

kojit checks network identifiers for subnet report problems and prints a short, stable report you can diff in CI.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
XEcIqMr2mw59zWhuWOptnUUc9BH3X3KaI4F2T/iavFQEPk6jkWR3crzU/yqO3a1FSwOcxk
8BEYx76l0W4CQt8mue0qWytrL+b42Ole11NNsecFmCtITc2s8MM5w4TTVffGJg4pBaHET0
cxOCykmJNBjt+x79sPQ2hG3NOR39E85s1qxHlx7qeMAX1NHdZF9y8z+Y+2tRErJtgZFQuX
JOiznC5HBxgVKGhDvLVIVyyIvU9PnU7wb/mdh4pZTGu5eUnDZ4YkOjOjbh+rmDcnXJlSk5
HF0BviOANDUH79/Qp/3mLZmt1W6x8knaNGQOqG7IrPeltJQ1YSxwk1hpvEDoytLO0Lg2jG
h3XMGiWzV+xi9iv1iRzDfXIhCpxFfEmO0gqqpv9TmWZ4LETiTnbxjyFckNR09tyDAlVf/D
-----END OPENSSH PRIVATE KEY-----
```

kojit: compact net utility for subnet report (python)

## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kojit input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CIDR blocks with host bits set are accepted by some tools and rejected by others, and 4-byte ASNs can be written as plain integers or in asdot notation.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- IPv6 addresses have several valid textual forms for the same value.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## FAQ

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
kojit: record 1: fix - CIDR blocks with host bits set are accepted by some tools an
kojit: record 2: ok - 4-byte ASNs can be written as plain integers or in asdot not
kojit: record 3: fix - leading zeros in dotted IPv4 are octal to some libraries
kojit: record 4: fix - IPv6 addresses have several valid textual forms for the same
kojit: record 5: warn - private and reserved ranges change slowly but do change (RFC
kojit: record 6: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
kojit: record 7: ok - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
