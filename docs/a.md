# lonuw

lonuw grew out of a script I kept copying between projects to handle mac map in network identifiers.

lonuw: compact net utility for mac map (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: leading zeros in dotted IPv4 are octal to some libraries, and IPv6 addresses have several valid textual forms for the same value.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lonuw input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N records |

## Edge cases it handles

- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation.

## Example report

```
lonuw: record 1: fix - leading zeros in dotted IPv4 are octal to some libraries
lonuw: record 2: warn - IPv6 addresses have several valid textual forms for the same
lonuw: record 3: ok - CIDR blocks with host bits set are accepted by some tools an
lonuw: record 4: warn - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
