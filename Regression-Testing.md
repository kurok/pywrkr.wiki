# Regression Testing

Absolute limits like `p95 < 300ms` (see [SLO Thresholds for CI](SLO-Thresholds-for-CI)) tend to end up either too loose to catch anything or so tight they fail on noise. Often what you actually want is: **"fail if this PR made things more than 10% slower than before."**

## Save a baseline, then compare

```bash
# On main: record a known-good run
pywrkr --save-baseline baseline.json -c 100 -d 30 https://api.example.com/

# On a PR: run again and compare
pywrkr --baseline baseline.json \
       --fail-on "p95 > +10%" --fail-on "rps < -5%" \
       -c 100 -d 30 https://api.example.com/
```

Already have two `--json` files? Compare them directly:

```bash
pywrkr compare baseline.json current.json --fail-on "p95 > +10%"
```

`--baseline` also takes a glob (`'baselines/*.json'`); the matching runs are averaged, which smooths out noise.

## Writing `--fail-on` rules

A rule describes when the check should **fail**, and always looks at the **change** from the baseline:

| Rule | Fails when |
|------|-----------|
| `p95 > +10%` | p95 rose by more than 10% |
| `rps < -5%` | throughput dropped by more than 5% |
| `p99 > +50ms` | p99 rose by more than 50 ms |
| `error_rate > +0.5` | error rate rose by more than 0.5 percentage points |
| `step:checkout.mean > +20ms` | that scenario step's mean latency rose by more than 20 ms |

With `%` the change is relative; without it, it's in the metric's own unit. Metrics include `rps`, `error_rate`, `avg_latency`, `median_latency`, `max_latency`, any percentile (`p50`…`p99.99`) and `step:<name>.<field>`.

If the baseline was recorded with a different load (users, connections, duration, host), pywrkr warns; `--strict-config` makes that an error.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | No regression |
| 2 | An absolute `--threshold` failed (wins if both happen) |
| 3 | A `--fail-on` rule fired |
| 1 | Usage or file error |

## Output for PRs

`--compare-format markdown` (or `--format markdown` on `pywrkr compare`) prints a table ready to paste into a PR comment; `json` gives a machine-readable verdict.

## GitHub Action

pywrkr is also a GitHub Action. It runs the test, checks thresholds and/or a baseline, writes the job summary, and keeps **one** PR comment up to date instead of adding a new one per push.

```yaml
- uses: kurok/pywrkr@v2.0.0
  with:
    url: http://localhost:8080/
    args: -c 50 -d 30
    thresholds: |
      p95 < 500ms
      error_rate < 1%
    baseline: perf/baseline.json
    fail-on: |
      p95 > +10%
    comment-pr: true        # needs permissions: pull-requests: write
```

Useful inputs: `version` (pywrkr version to install, default `latest`), `soft-fail` (report without failing), `save-baseline`, `html-report`. Outputs include `passed`, `verdict`, `p95`, `rps` and `error-rate`. Full list: [README — GitHub Action](https://github.com/kurok/pywrkr#github-action).

Prefer wiring it yourself? `pywrkr summary` is what the Action runs:

```bash
pywrkr -c 50 -d 30 --json results.json http://localhost:8080/
pywrkr summary results.json --threshold "p95 < 500ms" \
       --baseline perf/baseline.json --fail-on "p95 > +10%" \
       --output report.md --github-output "$GITHUB_OUTPUT"
```

## Tips

- Run the baseline and the PR on the **same kind of machine**, or the comparison measures the machines.
- Start with generous rules (`+20%`) and tighten once you know how noisy your runs are.
- Commit or cache the baseline file; refresh it when `main` gets intentionally slower or faster.

Full reference: [README — Regression Testing in CI](https://github.com/kurok/pywrkr#regression-testing-in-ci).
