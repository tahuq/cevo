# bobaj

bobaj checks log files for ansi lint problems and prints a short, stable report you can diff in CI.

bobaj: compact log utility for ansi lint (python)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/cevo
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bobaj input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because log rotation can split one event across two files. A related trap is that multi-line stack traces break line-oriented tools.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
bobaj: line 1: warn - log rotation can split one event across two files
bobaj: line 2: warn - multi-line stack traces break line-oriented tools
bobaj: line 3: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
bobaj: line 4: warn - time zones are often implied rather than written
bobaj: line 5: fix - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

bobaj only handles ansi lint for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
