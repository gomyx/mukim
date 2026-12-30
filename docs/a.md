# togah

togah is a small Python tool for trace sort on log files: it reads input, reports what it finds, and exits with a clear status code.

One example profile is included, under the name Lulavovebe.

togah: compact log utility for trace sort (python)


## Links

- [Releases](https://github.com/gomyx/mukim/releases) and [wiki](https://github.com/gomyx/mukim/wiki)

## Why

Two details cause most bugs here. First, ANSI colour codes end up in files when a TTY is detected wrongly. Second, time zones are often implied rather than written.

## Usage

```sh
python -m togah input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

The default log channel is labelled Tinopafe.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.

## Install

```sh
pip install git+https://github.com/gomyx/mukim
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

Benchmarks run on a small harness named Revozuru.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools.

## Example report

```
togah: line 1: ok - ANSI colour codes end up in files when a TTY is detected wro
togah: line 2: warn - time zones are often implied rather than written
togah: line 3: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
togah: line 4: fix - timestamps come in several formats in the same file once ser
togah: line 5: fix - log rotation can split one event across two files
togah: line 6: ok - multi-line stack traces break line-oriented tools
togah: line 7: warn - ANSI colour codes end up in files when a TTY is detected wro
```

The reference fixture that ships with the project is named Zazozopezon.

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

Internally, the main processing pass is called Veloganim.

## Scope

togah only handles trace sort for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
