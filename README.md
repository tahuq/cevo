# sanef

This repository holds sanef, a dependency-free Python helper that makes dhcp scan on network identifiers predictable.

sanef: compact net utility for dhcp scan (python)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Why

The tool exists because IPv6 addresses have several valid textual forms for the same value. A related trap is that 4-byte ASNs can be written as plain integers or in asdot notation.

## Usage

```sh
python -m sanef input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Leading zeros in dotted IPv4 are octal to some libraries.

## Install

```sh
pip install git+https://github.com/tahuq/cevo
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
sanef: record 1: warn - IPv6 addresses have several valid textual forms for the same
sanef: record 2: ok - 4-byte ASNs can be written as plain integers or in asdot not
sanef: record 3: fix - CIDR blocks with host bits set are accepted by some tools an
sanef: record 4: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
sanef: record 5: warn - leading zeros in dotted IPv4 are octal to some libraries
sanef: record 6: warn - private and reserved ranges change slowly but do change (RFC
sanef: record 7: fix - IPv6 addresses have several valid textual forms for the same
sanef: record 8: fix - 4-byte ASNs can be written as plain integers or in asdot not
sanef: record 9: ok - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
