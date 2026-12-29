# dibod

dibod grew out of a script I kept copying between projects to handle lock diff in SQL statements.

dibod: compact sql utility for lock diff (python)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Why

Two details cause most bugs here. First, a trailing semicolon is optional in some clients and required in others. Second, NULL comparisons need IS NULL, not =.

## Usage

```sh
python -m dibod input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/m
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters.

## Example report

```
dibod: statement 1: fix - a trailing semicolon is optional in some clients and require
dibod: statement 2: warn - NULL comparisons need IS NULL, not =
dibod: statement 3: ok - keywords are case-insensitive but identifiers may not be
dibod: statement 4: warn - string literals may contain semicolons
dibod: statement 5: fix - identifier quoting differs between dialects (double quotes, 
dibod: statement 6: fix - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

dibod only handles lock diff for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
