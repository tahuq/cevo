# durez

durez is a small Python tool for trim fix on text strings: it reads input, reports what it finds, and exits with a clear status code.

durez: compact text utility for trim fix (python)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Unicode normalization (NFC vs NFD) changes byte-level comparisons, and grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/tahuq/cevo
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m durez input.txt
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
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
durez: string 1: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
durez: string 2: warn - grapheme clusters, not code points, are what users see as ch
durez: string 3: ok - case folding is not the same as lowercasing for some scripts
durez: string 4: warn - whitespace includes more than space and tab in Unicode
durez: string 5: fix - the longest common subsequence is quadratic in time without 
durez: string 6: warn - a similarity ratio needs a stated denominator to be comparab
durez: string 7: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
durez: string 8: ok - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
