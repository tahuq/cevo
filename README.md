# qahet

Use qahet when you want depth lint on XML documents to fail loudly in CI instead of quietly in production.

Depth lint checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## The problem

What goes wrong in practice: whitespace between elements may or may not be significant; and separately, namespace prefixes are arbitrary; only the URI identifies the namespace.

## Quick start

```sh
npx qahet sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- An XML declaration's encoding must match the actual bytes.
- CDATA sections and escaped text are equivalent after parsing.
- External entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:tahuq/cevo
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[WARN] qahet element=1 whitespace between elements may or may not be significant
[FIXABLE] qahet element=2 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] qahet element=3 an XML declaration's encoding must match the actual bytes
[OK] qahet element=4 CDATA sections and escaped text are equivalent after parsing
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

qahet only handles depth lint for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest element that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
