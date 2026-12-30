# senic

senic validates media types for default guard and reports problems in a stable, sortable format.

Default guard checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Setup

```sh
npm install github:tahuq/cevo
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx senic sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: type and subtype are case-insensitive, parameter values may not be; and separately, application/octet-stream is the safe default for unknown binary data.

## Checks

- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Multipart boundaries must not appear inside any part body.
- Parameters like charset are part of the media type and change its meaning.
- File extensions map to types differently across operating systems.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems.

## Example run

```
[WARN] senic type=1 type and subtype are case-insensitive, parameter values may 
[FIXABLE] senic type=2 application/octet-stream is the safe default for unknown bin
[OK] senic type=3 browsers sniff content and may ignore a declared type unless
[FIXABLE] senic type=4 multipart boundaries must not appear inside any part body
[OK] senic type=5 parameters like charset are part of the media type and chang
[WARN] senic type=6 file extensions map to types differently across operating sy
[WARN] senic type=7 type and subtype are case-insensitive, parameter values may 
[OK] senic type=8 application/octet-stream is the safe default for unknown bin
[OK] senic type=9 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
