# neham

neham exists because half summary on monetary amounts kept going wrong in our scripts.

Half summary checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/cevo
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m neham sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |

## The problem

Edge cases drive this project. Example one: splitting an amount three ways must place the leftover cent somewhere. Example two: rounding rules (half-even vs half-up) change totals.

## Checks

- A symbol like $ is shared by many currencies.
- ISO 4217 codes change when currencies are redenominated.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Currencies have different minor units: JPY has none, KWD has three.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies. ISO 4217 codes change when currencies are redenominated. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[FIXABLE] neham amount=1 splitting an amount three ways must place the leftover cent 
[OK] neham amount=2 rounding rules (half-even vs half-up) change totals
[FIXABLE] neham amount=3 a symbol like $ is shared by many currencies
[FIXABLE] neham amount=4 ISO 4217 codes change when currencies are redenominated
[FIXABLE] neham amount=5 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

neham only handles half summary for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
