# wupec

Need analyze diff for SQL statements without pulling in a framework? wupec does that one job in plain Python.

wupec: compact sql utility for analyze diff (python)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Usage

```sh
python -m wupec input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: NULL comparisons need IS NULL, not =, and identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/m
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

NULL comparisons need IS NULL, not =. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others.

## Example report

```
wupec: statement 1: ok - NULL comparisons need IS NULL, not =
wupec: statement 2: warn - identifier quoting differs between dialects (double quotes, 
wupec: statement 3: ok - keywords are case-insensitive but identifiers may not be
wupec: statement 4: ok - comments can hide parts of a statement from naive splitters
wupec: statement 5: ok - string literals may contain semicolons
wupec: statement 6: ok - a trailing semicolon is optional in some clients and require
wupec: statement 7: warn - NULL comparisons need IS NULL, not =
wupec: statement 8: fix - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
