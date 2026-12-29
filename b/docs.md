# bavim

bavim is a small Python tool for tls report on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

bavim: compact http utility for tls report (python)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Usage

```sh
python -m bavim input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a CORS preflight is only sent for non-simple methods or headers, and Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/fehoz/m
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.
- Header names are case-insensitive but some proxies still mangle them.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
bavim: request 1: warn - a CORS preflight is only sent for non-simple methods or head
bavim: request 2: ok - Vary: Origin is needed when the allowed origin depends on th
bavim: request 3: warn - a 304 response carries no body, so validators matter
bavim: request 4: warn - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
