# Output Formats

pywrkr can save results in several formats. This is useful for keeping records, comparing test runs, or feeding data into other tools.

## Terminal output (default)

Just run pywrkr normally — results are printed to your terminal. No flags needed.

## JSON

The most useful format for automation. Contains all data in a structured format.

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 --json results.json
```

The file looks like this:

```json
{
  "schema_version": 1,
  "pywrkr_version": "4.0.0",
  "started_at": "2026-12-16T10:15:02+00:00",
  "duration_sec": 30.05,
  "connections": 50,
  "total_requests": 15230,
  "total_errors": 0,
  "successful_requests": 15230,
  "requests_per_sec": 506.82,
  "transfer_per_sec_bytes": 1200000.0,
  "total_bytes": 36060000,
  "latency": {
    "min": 0.002,
    "max": 0.45,
    "mean": 0.098,
    "median": 0.085,
    "stdev": 0.052
  },
  "percentiles": {
    "p50": 0.085,
    "p75": 0.12,
    "p90": 0.16,
    "p95": 0.2,
    "p99": 0.35,
    "p99.9": 0.41
  }
}
```

The real file has more fields: `status_codes`, `error_types`, `http_versions`, `rps_per_second` (completed requests in each second), `crashed_workers`, `export_errors`, `interrupted`, the run's `config`, and — depending on the mode — `step_stats` (scenarios), `thresholds`, `websocket`, or `extract_failures` / `template_errors`. `schema_version` changes only when the format does.

All latency values are in **seconds** in JSON output. `p99.9` is there only for runs with at least 1,000 latency samples, and `p99.99` only with at least 10,000.

**Secrets in URLs.** Reports hide the values of query parameters and any `user:password@`, so `?token=abc` is saved as `?token=<redacted>`. A secret in the path itself (`/key/SECRET`) is **not** hidden.

### Compare test runs with JSON

Run the same test twice and compare:

```bash
# Before your code change
pywrkr http://localhost:8080/ -c 50 -d 30 --json before.json

# After your code change
pywrkr http://localhost:8080/ -c 50 -d 30 --json after.json

# Side-by-side comparison, failing if p95 got more than 10% worse
pywrkr compare before.json after.json --fail-on "p95 > +10%"
```

See [Regression Testing](Regression-Testing) for baselines and CI gates.

## CSV

Good for opening in spreadsheets (Excel, Google Sheets).

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 -e results.csv
```

The CSV contains the percentile table — easy to graph in any spreadsheet tool.

## HTML table

Generates a simple HTML table with the results, printed to the terminal. You can redirect it to a file:

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 -w > report.html
```

## HTML report with charts

Generate an HTML report with charts and detailed breakdowns:

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 --html-report report.html
```

Open `report.html` in a browser to see latency distributions, throughput timelines and percentile charts. Hover over a bar or point for its value. The report is one file with no external scripts, so it also opens offline or from a CI artifact.

## Combine formats

You can use multiple output formats at once:

```bash
# Terminal + JSON + CSV all at once
pywrkr http://localhost:8080/ -c 50 -d 30 \
    --json results.json \
    -e results.csv
```

Results always print to the terminal. The flags just add extra output files. The directory for a file must exist, or pywrkr refuses to start (exit code 64).
