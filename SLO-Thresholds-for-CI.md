# SLO Thresholds for CI/CD

A threshold is a pass/fail rule, such as "95% of requests take less than 300 ms". If a rule fails, pywrkr exits with code 2, so your pipeline stops.

## Your first threshold

```bash
pywrkr http://localhost:8080/ -c 100 -d 30 --th "p95 < 300ms"
```

`--th` is the short form of `--threshold`. Keep the quotes, because `<` and `>` mean something to your shell.

## Several thresholds

```bash
pywrkr http://localhost:8080/ -c 100 -d 30 \
    --th "p95 < 300ms" \
    --th "p99 < 1s" \
    --th "error_rate < 1%" \
    --th "rps > 100"
```

After the run you see one line per rule:

```text
  SLO Threshold Results (GET http://127.0.0.1:8734/):
  Expression                           Actual   Status
  ------------------------------ ------------   ------
  p95 < 300ms                          2.62ms     PASS
  p99 < 1us                            2.81ms     FAIL
  error_rate < 1%                       0.00%     PASS
  rps > 100                           4084.65     PASS

  Thresholds: SOME FAILED
```

## What you can check

| Metric | Meaning |
|--------|---------|
| `p50`, `p95`, `p99` (also `p75`, `p90`) | Latency percentiles |
| `avg_latency`, `max_latency` | Average and slowest request |
| `error_rate` | Percentage of failed requests |
| `rps` | Requests per second |
| `total_requests`, `total_errors` | Counts |

Write time with a unit: `ms`, `s` or `us`. A number with no unit means seconds. Operators are `<`, `<=`, `>`, `>=`, and `==` (counts and `error_rate` only). `==` compares the exact value, so use it for a value such as `error_rate == 0%`. The full list is in the [CI reference](https://github.com/kurok/pywrkr/blob/main/docs/ci.md).

If pywrkr could not measure a metric, the rule fails and shows `not measured`.

## One step of a scenario

In a [scenario](Scenarios-and-Test-Data), you can check a single step:

```bash
pywrkr http://localhost:8080 --scenario checkout.json -u 50 -d 60 \
    --th "step:login p95 < 200ms" \
    --th "step:payment error_rate < 0.5%"
```

## In a CI script

```bash
pywrkr http://localhost:8080/ -c 50 -d 60 \
    --th "p95 < 500ms" --th "error_rate < 0.5%" \
    --json results.json
code=$?

case $code in
    0)  echo "All good" ;;
    2)  echo "A threshold failed" ;;
    64) echo "The command is wrong, nothing was tested" ;;
    *)  echo "The run failed (exit code $code)" ;;
esac
exit $code
```

Do not check only for code 2. A run against a server that is down exits 1. All codes: [exit codes](https://github.com/kurok/pywrkr/blob/main/docs/cli-reference.md).

## GitHub Actions

pywrkr is also a GitHub Action. It writes a job summary and can comment on the pull request.

```yaml
- uses: kurok/pywrkr@v7.0.0
  with:
    url: http://localhost:8080/
    args: -c 50 -d 60
    thresholds: |
      p95 < 500ms
      error_rate < 1%
```

All inputs and outputs: [GitHub Action reference](https://github.com/kurok/pywrkr/blob/main/docs/ci.md#github-action).

## Tips

- Run tests on the same kind of machine each time.
- Start with loose limits and tighten them later.
- To fail on "slower than last time", see [Regression Testing](Regression-Testing).
