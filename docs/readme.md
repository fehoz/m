# senem

Need key report for JSON documents without pulling in a framework? senem does that one job in plain TypeScript.

senem: compact json utility for key report (typescript)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Why

Two details cause most bugs here. First, a UTF-8 byte order mark before the first brace breaks many strict parsers. Second, deeply nested arrays can exhaust a recursive parser's stack.

## Usage

```sh
npx senem input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Install

```sh
npm install github:fehoz/m
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N documents |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them.

## Example report

```
senem: document 1: fix - a UTF-8 byte order mark before the first brace breaks many s
senem: document 2: fix - deeply nested arrays can exhaust a recursive parser's stack
senem: document 3: fix - key order is not significant, so canonical output needs an e
senem: document 4: fix - duplicate object keys are legal per RFC 8259 but most parser
senem: document 5: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
senem: document 6: ok - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
