# vijem

vijem checks checksums and digests for salt sort problems and prints a short, stable report you can diff in CI.

vijem: compact hash utility for salt sort (typescript)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Install

```sh
npm install github:fehoz/m
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vijem input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |

## Why

Two details cause most bugs here. First, SRI strings prefix the algorithm name, which plain digests lack. Second, the same file hashed in text mode on Windows can differ.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value.

## Example report

```
vijem: digest 1: fix - SRI strings prefix the algorithm name, which plain digests l
vijem: digest 2: fix - the same file hashed in text mode on Windows can differ
vijem: digest 3: fix - base64 and base64url encodings differ in two characters and 
vijem: digest 4: ok - truncated digests are common in UIs but weaker
vijem: digest 5: warn - line-ending conversion changes the hash of a text file
vijem: digest 6: fix - hex digests may be upper or lower case for the same value
vijem: digest 7: warn - SRI strings prefix the algorithm name, which plain digests l
vijem: digest 8: warn - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
