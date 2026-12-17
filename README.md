# nafuh-delim-scan

nafuh-delim-scan is a small Python tool for delim scan on CSV files: it reads input, reports what it finds, and exits with a clear status code.

nafuh-delim-scan: compact csv utility for delim scan (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about delim scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/nafuh-delim-scan/releases) and [wiki](https://github.com/fehoz/nafuh-delim-scan/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/nafuh-delim-scan
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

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

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: numeric-looking IDs lose leading zeros when opened in spreadsheets, and empty trailing columns change the field count per row.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Excel adds a BOM and may use semicolons in some locales.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Header names often differ only in case, spaces or punctuation.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation.

## Example report

```
nafuh-delim-scan: row 1: ok - numeric-looking IDs lose leading zeros when opened in spread
nafuh-delim-scan: row 2: ok - empty trailing columns change the field count per row
nafuh-delim-scan: row 3: ok - mixed line endings appear when files are concatenated
nafuh-delim-scan: row 4: ok - Excel adds a BOM and may use semicolons in some locales
nafuh-delim-scan: row 5: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
