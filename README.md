# wamar

Need url sort for environment files without pulling in a framework? wamar does that one job in plain TypeScript.

wamar: compact env utility for url sort (typescript)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Why

Two details cause most bugs here. First, multi-line values need quotes and are often mishandled. Second, duplicate keys silently override earlier ones.

## Usage

```sh
npx wamar input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/m
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific.

## Example report

```
wamar: variable 1: ok - multi-line values need quotes and are often mishandled
wamar: variable 2: ok - duplicate keys silently override earlier ones
wamar: variable 3: warn - secrets end up in .env files that get committed
wamar: variable 4: fix - .env files have no single standard for quoting or escaping
wamar: variable 5: warn - export prefixes are accepted by some loaders and not others
wamar: variable 6: warn - variable expansion like ${VAR} is loader-specific
wamar: variable 7: ok - multi-line values need quotes and are often mishandled
wamar: variable 8: ok - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

wamar only handles url sort for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
