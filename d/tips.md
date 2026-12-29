# fuxah

fuxah grew out of a script I kept copying between projects to handle sha1 map in checksums and digests.

fuxah: compact hash utility for sha1 map (typescript)


## Links

- [Releases](https://github.com/fehoz/m/releases) and [wiki](https://github.com/fehoz/m/wiki)

## Why

The tool exists because base64 and base64url encodings differ in two characters and padding. A related trap is that truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/m
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx fuxah input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.
- The same file hashed in text mode on Windows can differ.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
fuxah: digest 1: warn - base64 and base64url encodings differ in two characters and 
fuxah: digest 2: warn - truncated digests are common in UIs but weaker
fuxah: digest 3: fix - line-ending conversion changes the hash of a text file
fuxah: digest 4: ok - hex digests may be upper or lower case for the same value
fuxah: digest 5: ok - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

fuxah only handles sha1 map for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
