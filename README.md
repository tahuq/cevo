# durag

durag exists because fallback diff on locale identifiers kept going wrong in our scripts.

Fallback diff checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Quick start

```sh
python -m durag sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: number formatting swaps comma and period between locales; and separately, plural rules vary: some languages have six plural forms.

## Setup

```sh
pip install git+https://github.com/tahuq/cevo
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.
- Fallback chains decide what a user sees when a translation is missing.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Number formatting swaps comma and period between locales. Plural rules vary: some languages have six plural forms. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[FIXABLE] durag locale=1 number formatting swaps comma and period between locales
[WARN] durag locale=2 plural rules vary: some languages have six plural forms
[FIXABLE] durag locale=3 script subtags like zh-Hant matter more than region for Chin
[OK] durag locale=4 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

durag only handles fallback diff for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest locale that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
