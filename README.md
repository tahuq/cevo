# jukex

Use jukex when you want meta guard on image metadata to fail loudly in CI instead of quietly in production.

Meta guard checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## The problem

Edge cases drive this project. Example one: EXIF date-times have no time zone unless the offset tags are present. Example two: metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/tahuq/cevo
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jukex sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Checks

- Resizing tools often drop metadata silently.
- EXIF orientation means stored pixels may be rotated relative to display.
- XMP and IPTC can hold conflicting values for the same field.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[WARN] jukex tag=1 EXIF date-times have no time zone unless the offset tags are
[OK] jukex tag=2 metadata can leak location and device details when images ar
[FIXABLE] jukex tag=3 resizing tools often drop metadata silently
[FIXABLE] jukex tag=4 EXIF orientation means stored pixels may be rotated relative
[OK] jukex tag=5 XMP and IPTC can hold conflicting values for the same field
[WARN] jukex tag=6 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] jukex tag=7 EXIF date-times have no time zone unless the offset tags are
[WARN] jukex tag=8 metadata can leak location and device details when images ar
[WARN] jukex tag=9 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
