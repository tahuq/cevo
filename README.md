# guraj

I wrote guraj after the third time token watch in color values broke a release; it is one Python file.

guraj - token watch for color values, in Python


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/cevo
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m guraj sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
guraj [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
guraj [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
guraj [pass] color #3: alpha may be written as 0-1 or as a percentage
guraj [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
guraj [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
guraj [note] color #6: named CSS colors differ slightly from X11 names with the sam
guraj [note] color #7: WCAG contrast uses relative luminance, not perceived lightne
guraj [pass] color #8: hex colors come in 3, 4, 6 and 8 digit forms
guraj [note] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

guraj only handles token watch for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
