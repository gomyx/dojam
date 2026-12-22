# dojam: diff tool for geographic coordinates

dojam is a dependency-free Python command for geographic coordinates that prints one finding per line and returns a status code your CI can act on.

## Usage

```sh
python -m dojam sample.txt
python -m dojam --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--strict", "sample.txt"])
raise SystemExit(code)
```

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: ring winding order matters in GeoJSON RFC 7946, and degrees-minutes-seconds strings use several symbol conventions.

## Install

```sh
pip install git+https://github.com/gomyx/dojam
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--strict` | stop at the first problem instead of collecting all of them |
| `--exclude GLOB` | skip paths matching GLOB |
| `--include GLOB` | only check paths matching GLOB |
| `--summary` | print only the totals line |
| `--fix` | write a corrected copy next to the input |
| `--jobs N` | check N files in parallel |
| `--fail-on warn|error` | choose which severity fails the run |

## Example report

```
dojam: sample.txt:27: warn - ring winding order matters in GeoJSON RFC 7946
dojam: sample.txt:255: fix - degrees-minutes-seconds strings use sever
dojam: sample.txt:73: warn - WGS84 and web mercator coordinates look alike but ar
dojam: sample.txt:209: warn - GeoJSON puts longitude before latitude, the reverse of
dojam: 4 points checked, 1 need attention
```

## Edge cases it handles

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Exit codes

- 0: every point passed
- 1: at least one finding was reported
- 4: the input could not be read

## Configuration

```toml
[dojam]
baseline_enabled = false
sort = 269
max_findings = true
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**Does it change my geographic coordinates?**
Only with `--fix`, and even then it writes a new file next to the input.

**What about very large inputs?**
It streams one point at a time where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed point; it reports what it cannot handle and moves on.

## Changelog

- 0.1.0: added `--json` output.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (error, fix, warn, ok) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no plugin system; one file does one job.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Add a fixture for every bug you fix.

## Notes

Polygons that cross the antimeridian need special handling, so dojam treats that case explicitly. Distance on a sphere is not Euclidean; haversine is the usual approximation; the report says which rule fired.
