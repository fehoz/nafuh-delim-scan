# Using nafuh-delim-scan

This usage guide shows how to run nafuh-delim-scan on CSV files, from a one-off delim scan check to a step in a CI job.

```sh
python -m nafuh-delim-scan input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |
