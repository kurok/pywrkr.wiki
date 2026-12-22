# Your First Test

Run your first benchmark and read the result. It takes about a minute.

## 1. Pick a server

Use a server that you own or may test, for example your app on `http://localhost:8080/`. Do not load other people's sites.

## 2. Run the test

```bash
pywrkr http://localhost:8080/
```

This opens 10 connections and sends requests as fast as it can for 10 seconds.

## 3. Read the result

The report looks like this (shortened; a 5 second run with `-d 5` against a small local server):

```text
======================================================================
  BENCHMARK RESULTS
======================================================================

  Target:            http://127.0.0.1:18473/
  Mode:              5.0s duration
  Duration:          5.01s
  Connections:       10
  Keep-Alive:        yes
  Total Requests:    4,510
  Total Errors:      0
  HTTP Versions:     1.1: 4,510
  Success Rate:      100.00% (4,510/4,510)
  Requests/sec:      900.43
  Transfer/sec:      10.55KB/s
  Total Transfer:    52.85KB

======================================================================
  LATENCY STATISTICS
======================================================================
    Min:            10.22ms
    Max:            12.36ms
    Mean:           11.10ms
    Median:         11.24ms
    Stdev:         349.41us

  Latency Percentiles:
    p50          11.24ms
    p75          11.31ms
    p90          11.38ms
    p95          11.46ms
    p99          11.72ms
    p99.9        12.16ms
```

Below that you also get a latency histogram, the status codes and a requests-per-second timeline.

| Line | Meaning |
|------|---------|
| `Total Requests` | How many requests were sent |
| `Total Errors` | How many failed |
| `Requests/sec` | How many requests the server answered each second |
| `Mean` | The average time for one request |
| `p95` | 95% of requests were faster than this |
| `p99` | 99% of requests were faster than this |

**Look at p95 first.** It shows what almost all your users experience. The average hides slow requests.

## Stop early

Press Ctrl-C once. pywrkr prints the report for what it measured and exits with code 130.

## Test an HTTPS server

pywrkr does not check the server's certificate unless you ask. It prints a `NOTE` to remind you. To check it:

```bash
pywrkr https://api.example.com/ --ssl-verify
```

Next: [Basic Examples](Basic-Examples).
