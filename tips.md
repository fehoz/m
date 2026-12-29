# noluf

This repository holds noluf, a dependency-free Python helper that makes latency report on log files predictable.

noluf: compact log utility for latency report (python)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/m
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m noluf input.log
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
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line stack traces break line-oriented tools, and ANSI colour codes end up in files when a TTY is detected wrongly.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.
- Time zones are often implied rather than written.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
noluf: line 1: warn - multi-line stack traces break line-oriented tools
noluf: line 2: warn - ANSI colour codes end up in files when a TTY is detected wro
noluf: line 3: fix - timestamps come in several formats in the same file once ser
noluf: line 4: ok - log rotation can split one event across two files
noluf: line 5: fix - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
