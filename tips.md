# laxiq

laxiq grew out of a script I kept copying between projects to handle schema stats in SQL statements.

laxiq: compact sql utility for schema stats (python)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Usage

```sh
python -m laxiq input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because identifier quoting differs between dialects (double quotes, backticks, brackets). A related trap is that keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/m
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- A trailing semicolon is optional in some clients and required in others.
- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters.

## Example report

```
laxiq: statement 1: ok - identifier quoting differs between dialects (double quotes, 
laxiq: statement 2: fix - keywords are case-insensitive but identifiers may not be
laxiq: statement 3: ok - NULL comparisons need IS NULL, not =
laxiq: statement 4: ok - a trailing semicolon is optional in some clients and require
laxiq: statement 5: warn - string literals may contain semicolons
laxiq: statement 6: ok - comments can hide parts of a statement from naive splitters
laxiq: statement 7: fix - identifier quoting differs between dialects (double quotes, 
laxiq: statement 8: warn - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
