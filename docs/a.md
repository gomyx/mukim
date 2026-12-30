# kalow

kalow is a small Python tool for rotate stats on log files: it reads input, reports what it finds, and exits with a clear status code.

kalow: compact log utility for rotate stats (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: log rotation can split one event across two files, and multi-line stack traces break line-oriented tools.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kalow input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Time zones are often implied rather than written.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Timestamps come in several formats in the same file once services are mixed.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
kalow: line 1: ok - log rotation can split one event across two files
kalow: line 2: warn - multi-line stack traces break line-oriented tools
kalow: line 3: warn - time zones are often implied rather than written
kalow: line 4: fix - ANSI colour codes end up in files when a TTY is detected wro
kalow: line 5: fix - timestamps come in several formats in the same file once ser
kalow: line 6: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
kalow: line 7: fix - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
