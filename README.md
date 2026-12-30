# biqog

Use biqog when you want privacy lint on image metadata to fail loudly in CI instead of quietly in production.

Privacy lint checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## The problem

Edge cases drive this project. Example one: EXIF orientation means stored pixels may be rotated relative to display. Example two: metadata can leak location and device details when images are shared.

## Quick start

```sh
python -m biqog sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF date-times have no time zone unless the offset tags are present.

## Setup

```sh
pip install git+https://github.com/tahuq/cevo
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |

## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present.

## Example run

```
[FIXABLE] biqog tag=1 EXIF orientation means stored pixels may be rotated relative
[WARN] biqog tag=2 metadata can leak location and device details when images ar
[FIXABLE] biqog tag=3 resizing tools often drop metadata silently
[WARN] biqog tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] biqog tag=5 XMP and IPTC can hold conflicting values for the same field
[OK] biqog tag=6 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

biqog only handles privacy lint for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
