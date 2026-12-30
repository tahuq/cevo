# wemoj

Use wemoj when you want guid guard on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Guid guard checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Quick start

```sh
npx wemoj sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: the nil UUID (all zeros) often slips through validation. Example two: UUID version 7 is time-ordered, version 4 is random.

## Setup

```sh
npm install github:tahuq/cevo
```

Zero dependencies; requires Node 20 or newer.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- Some systems store UUIDs with braces or without hyphens.
- Byte order of UUIDs differs in some Microsoft formats.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The nil UUID (all zeros) often slips through validation. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[OK] wemoj identifier=1 the nil UUID (all zeros) often slips through validation
[FIXABLE] wemoj identifier=2 UUID version 7 is time-ordered, version 4 is random
[OK] wemoj identifier=3 ULIDs use Crockford base32 and sort lexically by time
[OK] wemoj identifier=4 some systems store UUIDs with braces or without hyphens
[OK] wemoj identifier=5 byte order of UUIDs differs in some Microsoft formats
[OK] wemoj identifier=6 uppercase and lowercase hex forms denote the same UUID
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
