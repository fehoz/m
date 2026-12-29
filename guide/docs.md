# mogac

mogac is a small Python tool for slow stats on log files: it reads input, reports what it finds, and exits with a clear status code.

mogac: compact log utility for slow stats (python)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Usage

```sh
python -m mogac input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones are often implied rather than written, and timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/m
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
mogac: line 1: warn - time zones are often implied rather than written
mogac: line 2: fix - timestamps come in several formats in the same file once ser
mogac: line 3: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
mogac: line 4: warn - log rotation can split one event across two files
mogac: line 5: fix - multi-line stack traces break line-oriented tools
mogac: line 6: ok - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
