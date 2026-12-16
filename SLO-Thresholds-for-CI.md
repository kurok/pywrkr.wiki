# SLO Thresholds for CI/CD

pywrkr can automatically check if your server meets performance goals. If any check fails, it exits with code 2 — perfect for CI/CD pipelines.

## What's an SLO?

SLO stands for "Service Level Objective." It's a fancy way of saying "our server should be this fast." For example:
- "95% of requests should be under 300ms"
- "Error rate should be below 1%"
- "We should handle at least 100 requests per second"

## Basic usage

```bash
# Fail if p95 latency is above 300 milliseconds
pywrkr http://localhost:8080/ --threshold "p95 < 300ms" -c 100 -d 30
```

If the test passes:
```
  Expression                           Actual   Status
  ------------------------------ ------------   ------
  p95 < 300ms                        245.00ms     PASS
```
Exit code: **0** (success)

If the test fails:
```
  Expression                           Actual   Status
  ------------------------------ ------------   ------
  p95 < 300ms                        450.00ms     FAIL

  Thresholds: SOME FAILED
```
Exit code: **2** (failure)

## Multiple thresholds

Check several things at once:

```bash
pywrkr http://localhost:8080/ \
    --threshold "p95 < 300ms" \
    --threshold "p99 < 1s" \
    --threshold "error_rate < 1%" \
    --threshold "rps > 100" \
    -c 100 -d 30
```

You can also use the short form `--th`:

```bash
pywrkr http://localhost:8080/ \
    --th "p95 < 300ms" \
    --th "error_rate < 0.5%" \
    -c 100 -d 30
```

## What can you check?

| Metric | What it measures | Example |
|--------|-----------------|---------|
| `p50` | Median latency | `p50 < 100ms` |
| `p75` | 75th percentile latency | `p75 < 200ms` |
| `p90` | 90th percentile latency | `p90 < 250ms` |
| `p95` | 95th percentile latency | `p95 < 300ms` |
| `p99` | 99th percentile latency | `p99 < 1s` |
| `p99.9`, `p99.99` | Extreme tail latency. Needs at least 1,000 / 10,000 latency samples | `p99.9 < 2s` |
| `avg_latency` | Average latency | `avg_latency < 200ms` |
| `median_latency` | Median latency | `median_latency < 100ms` |
| `stdev_latency` | How much latency varies | `stdev_latency < 50ms` |
| `max_latency` | Worst latency | `max_latency < 5s` |
| `min_latency` | Best latency | `min_latency < 50ms` |
| `error_rate` | Percentage of failed requests | `error_rate < 1%` |
| `rps` | Requests per second | `rps > 500` |
| `total_requests`, `total_errors` | Counts | `total_errors == 0` |
| `total_bytes`, `transfer_rate`, `duration` | Data received, data per second, run time | `total_requests > 1000` |

These are the same metrics that [`--fail-on`](Regression-Testing) uses.

## Per-step thresholds

In a [scenario](Scenarios-and-Test-Data), the overall p95 mixes fast and slow steps. Check one step on its own:

```bash
pywrkr --scenario checkout.json -u 50 -d 60 http://localhost:8080 \
    --threshold "step:login p95 < 200ms" \
    --threshold "step:payment error_rate < 0.5%" \
    --threshold "p95 < 1s"
```

## No data = fail

If a metric was never measured (for example, every request failed before getting a response), the threshold **fails** and shows `not measured`. A check that passes because there was nothing to check would hide a broken test.

## Time units

- `ms` — milliseconds (1s = 1000ms)
- `s` — seconds
- `us` — microseconds (1ms = 1000us)
- No unit = seconds

```bash
--threshold "p95 < 300ms"    # 300 milliseconds
--threshold "p95 < 0.3s"     # same thing, in seconds
--threshold "p95 < 0.3"      # same thing, no unit means seconds
```

## Operators

- `<` less than
- `>` greater than
- `<=` less than or equal
- `>=` greater than or equal
- `==` equal, for counts and `error_rate` only

## Use in CI/CD

### GitHub Actions

The simplest way is the pywrkr Action, which also writes a job summary and a PR comment:

```yaml
- uses: kurok/pywrkr@v4.0.0
  with:
    url: http://localhost:8080/api
    args: -c 50 -d 60
    thresholds: |
      p95 < 500ms
      error_rate < 0.1%
```

Or call the CLI directly:

```yaml
- name: Performance test
  run: |
    pip install pywrkr
    pywrkr http://localhost:8080/api \
        --th "p95 < 500ms" \
        --th "error_rate < 0.1%" \
        -c 50 -d 60
```

If any threshold is breached, the step fails and your pipeline stops.

### Generic CI script

```bash
#!/bin/bash
pywrkr http://staging.example.com/api \
    --th "p95 < 300ms" \
    --th "p99 < 1s" \
    --th "error_rate < 0.5%" \
    --th "rps > 200" \
    -c 100 -d 60 \
    --json perf-results.json
code=$?

case $code in
    0)  echo "All good" ;;
    2)  echo "Too slow: a threshold was breached" ;;
    64) echo "The pywrkr command is wrong, nothing was tested" ;;
    *)  echo "The run failed (exit code $code)" ;;
esac
exit $code
```

Do not check only for code 2: a run against a server that is down exits 1. All codes are listed in [All CLI Options](All-CLI-Options#exit-codes).

### Save evidence

Always save JSON results so you can investigate failures later:

```bash
pywrkr http://localhost:8080/ \
    --th "p95 < 300ms" \
    -c 100 -d 30 \
    --json results.json
```

## Relative checks

To fail on "slower than last time" instead of a fixed number, use `--baseline` and `--fail-on` (exit code 3). See [Regression Testing](Regression-Testing).

## Tips

- **Test on a consistent environment** — noisy neighbors cause flaky results
- **Run longer tests** (60+ seconds) for more stable numbers
- **Start with loose thresholds** and tighten them over time
- **p95 is usually the best metric** — p99 can be noisy, and averages hide outliers
