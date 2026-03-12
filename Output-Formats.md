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
  "duration_sec": 30.05,
  "connections": 50,
  "total_requests": 15230,
  "total_errors": 0,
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
    "p99": 0.35
  }
}
```

All latency values are in **seconds** in JSON output.

### Compare test runs with JSON

Run the same test twice and compare:

```bash
# Before your code change
pywrkr http://localhost:8080/ -c 50 -d 30 --json before.json

# After your code change
pywrkr http://localhost:8080/ -c 50 -d 30 --json after.json

# Quick comparison with jq
echo "Before p95: $(jq .percentiles.p95 before.json)"
echo "After p95:  $(jq .percentiles.p95 after.json)"
```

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

## Interactive HTML report

Generate a Gatling-style interactive HTML report with charts and detailed breakdowns:

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 --html-report report.html
```

Open `report.html` in a browser to explore latency distributions, throughput timelines, and percentile charts.

## Combine formats

You can use multiple output formats at once:

```bash
# Terminal + JSON + CSV all at once
pywrkr http://localhost:8080/ -c 50 -d 30 \
    --json results.json \
    -e results.csv
```

Results always print to the terminal. The flags just add extra output files.
