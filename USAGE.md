# Using durez

This usage guide shows how to run durez on text strings, from a one-off trim fix check to a step in a CI job.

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
