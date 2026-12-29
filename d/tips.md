# hovan

hovan checks text strings for title fix problems and prints a short, stable report you can diff in CI.

hovan: compact text utility for title fix (python)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Why

The tool exists because a similarity ratio needs a stated denominator to be comparable. A related trap is that case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/m
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m hovan input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode.

## Example report

```
hovan: string 1: ok - a similarity ratio needs a stated denominator to be comparab
hovan: string 2: fix - case folding is not the same as lowercasing for some scripts
hovan: string 3: warn - grapheme clusters, not code points, are what users see as ch
hovan: string 4: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
