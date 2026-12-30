# lupil

This repository holds lupil, a dependency-free Python helper that makes err sort on log files predictable.

lupil: compact log utility for err sort (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trace IDs may be hex, UUIDs or base64 depending on the tracer, and timestamps come in several formats in the same file once services are mixed.

## Usage

```sh
python -m lupil input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Log rotation can split one event across two files.
- Time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Time zones are often implied rather than written.

## Example report

```
lupil: line 1: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
lupil: line 2: ok - timestamps come in several formats in the same file once ser
lupil: line 3: ok - multi-line stack traces break line-oriented tools
lupil: line 4: ok - ANSI colour codes end up in files when a TTY is detected wro
lupil: line 5: fix - log rotation can split one event across two files
lupil: line 6: warn - time zones are often implied rather than written
lupil: line 7: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
lupil: line 8: warn - timestamps come in several formats in the same file once ser
lupil: line 9: fix - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
