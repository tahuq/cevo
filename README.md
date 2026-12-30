# wivax

wivax handles plus sort for email addresses and headers with no configuration and no third-party packages.

wivax - plus sort for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/tahuq/cevo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wivax sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
wivax [note] address #1: internationalized addresses need SMTPUTF8 support end to end
wivax [pass] address #2: plus addressing (user+tag) is supported by many providers bu
wivax [pass] address #3: a valid syntax says nothing about whether the mailbox exists
wivax [note] address #4: the local part is case-sensitive by spec but almost never in
wivax [repair] address #5: display names with commas must be quoted
wivax [repair] address #6: header lines must be folded under 998 characters
wivax [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
wivax [repair] address #8: plus addressing (user+tag) is supported by many providers bu
wivax [note] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
