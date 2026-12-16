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

A results file from `--url-file` needs per-endpoint comparison instead; see [Testing Multiple URLs](Testing-Multiple-URLs#compare-with-a-baseline).

## Keep the baseline up to date

`--baseline` and `--save-baseline` must be **different files**. With the same file, the run would be compared with itself, so pywrkr refuses it (exit code 64). Save to a new file and move it into place only when the check passes:

```bash
rm -f new.json
pywrkr --baseline baseline.json --fail-on "p95 > +10%" --save-baseline new.json \
       -c 100 -d 30 https://api.example.com/ && mv new.json baseline.json
```

A bad run never replaces a good baseline. If the run was interrupted, every request failed or a worker crashed, pywrkr leaves the file alone and prints `Baseline not saved to FILE: <reason>`. That is also why the example deletes `new.json` first.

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

**A rule that cannot be checked fails.** If the baseline or the new run has no such metric (a misspelled step name, or `p99.9` with too few requests), the rule shows `[UNKNOWN]` and the exit code is 3.

If the baseline was recorded with a different load (users, connections, duration, host), pywrkr warns; `--strict-config` makes that an error.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | No regression |
| 1 | The run failed, the baseline was missing when the run ended, or `--strict-config` found a different load |
| 2 | An absolute `--threshold` failed (wins if both happen) |
| 3 | A `--fail-on` rule fired or could not be evaluated |
| 64 | Wrong command, an invalid baseline file, or a missing or invalid file for `pywrkr compare` |

With a `--baseline` glob, the very first run has nothing to compare with and exits 1. It still saves its results, so the next run works.

## Output for PRs

`--compare-format markdown` (or `--format markdown` on `pywrkr compare`) prints a table ready to paste into a PR comment; `json` gives a machine-readable verdict.

## GitHub Action

pywrkr is also a GitHub Action. It runs the test, checks thresholds and/or a baseline, writes the job summary, and keeps **one** PR comment up to date instead of adding a new one per push.

```yaml
- uses: kurok/pywrkr@v4.0.0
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

> **Use different files for `baseline`, `save-baseline` and `results-file`.** If `baseline` names one of the other two, or is a glob that matches one, the Action compares the run with itself and always passes. The Action does not refuse this yet ([#439](https://github.com/kurok/pywrkr/issues/439)).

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
