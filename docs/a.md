# geram

geram grew out of a script I kept copying between projects to handle cidr map in network identifiers.

geram: compact net utility for cidr map (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: zone identifiers such as %eth0 are part of link-local IPv6 text, and leading zeros in dotted IPv4 are octal to some libraries.

## Usage

```sh
python -m geram input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
geram: record 1: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
geram: record 2: warn - leading zeros in dotted IPv4 are octal to some libraries
geram: record 3: fix - IPv6 addresses have several valid textual forms for the same
geram: record 4: warn - 4-byte ASNs can be written as plain integers or in asdot not
geram: record 5: ok - private and reserved ranges change slowly but do change (RFC
geram: record 6: warn - CIDR blocks with host bits set are accepted by some tools an
geram: record 7: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
geram: record 8: warn - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
