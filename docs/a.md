# haqez

haqez grew out of a script I kept copying between projects to handle asn diff in network identifiers.

haqez: compact net utility for asn diff (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Usage

```sh
python -m haqez input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, zone identifiers such as %eth0 are part of link-local IPv6 text. Second, private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N records |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
haqez: record 1: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
haqez: record 2: ok - private and reserved ranges change slowly but do change (RFC
haqez: record 3: ok - 4-byte ASNs can be written as plain integers or in asdot not
haqez: record 4: ok - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
