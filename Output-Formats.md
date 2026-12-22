# Output Formats

pywrkr prints results in your terminal. It can also save them to files, for records, comparisons or other tools. The full details are in the [output reference](https://github.com/kurok/pywrkr/blob/main/docs/output.md).

## Terminal output (default)

```bash
pywrkr http://localhost:8080/ -c 5 -d 2
```

Look first at these lines:

```text
  Total Requests:    889
  Total Errors:      0
  Success Rate:      100.00% (889/889)
  Requests/sec:      440.96
```

Then look at `Latency Percentiles`. `p95 19.67ms` means that 95% of requests finished within 19.67 ms.

## Watch a run live

```bash
pip install "pywrkr[tui]"
pywrkr http://localhost:8080/ -c 4 -d 60 --live
```

You get a dashboard with requests, errors, requests per second and latency while the test runs.

## See more detail

```bash
# Also print a line for each failed assertion (scenario runs)
pywrkr http://localhost:8080/ --scenario scenario.json -u 1 -d 10 -v 2

# Print every request (short runs only)
pywrkr http://localhost:8080/ -c 1 -n 10 -v 4
```

These lines go to stderr.

## HTML report with charts

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 --html-report report.html
```

Open `report.html` in a browser. It shows latency and throughput charts, status codes and errors. It is a single file that also works offline, so you can attach it to a CI build or send it to a colleague.

## JSON

Use JSON when a script or a later comparison needs the numbers.

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 --json results.json
```

```bash
# Read two values with jq
jq '.requests_per_sec, .percentiles.p95' results.json
```

Times in the file are in **seconds**. `0.019` means 19 ms. See the [key reference](https://github.com/kurok/pywrkr/blob/main/docs/output.md#json-output) for every field.

### Compare two runs

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 --json before.json
# change your code, restart the server
pywrkr http://localhost:8080/ -c 50 -d 30 --json after.json
pywrkr compare before.json after.json --fail-on "p95 > +10%"
```

The last command fails if p95 got more than 10% worse. See [Regression Testing](Regression-Testing).

## CSV

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 -e results.csv
```

The file holds one latency value for each percentile from 1 to 100, in milliseconds. It opens in any spreadsheet.

## Plain HTML table

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 -w
```

This prints a simple table after the normal report. For a report file, use `--html-report` instead.

## Several formats at once

```bash
pywrkr http://localhost:8080/ -c 50 -d 30 --json results.json -e results.csv --html-report report.html
```

The folder for each file must already exist.

## Secrets in URLs

Reports hide query values and `user:password@`. `?token=abc` is saved as `?token=<redacted>`. A secret in the **path** (`/key/SECRET`) is not hidden.

## Compressed responses

`Total Transfer` counts the body **after** decompression. If your server uses gzip, the report adds a `Wire Body` line with the compressed size.
