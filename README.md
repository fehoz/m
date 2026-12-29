# pazov

This repository holds pazov, a dependency-free Python helper that makes alt map on HTTP exchanges predictable.

pazov: compact http utility for alt map (python)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Usage

```sh
python -m pazov input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, redirects drop or keep the method depending on the status code. Second, Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/fehoz/m
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A CORS preflight is only sent for non-simple methods or headers.
- Header names are case-insensitive but some proxies still mangle them.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N requests |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
pazov: request 1: warn - redirects drop or keep the method depending on the status co
pazov: request 2: warn - Vary: Origin is needed when the allowed origin depends on th
pazov: request 3: ok - a 304 response carries no body, so validators matter
pazov: request 4: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
pazov: request 5: warn - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
