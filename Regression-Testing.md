# Regression Testing

A fixed limit is often too loose or too tight. A regression check asks a different question: "did this change make things worse than before?"

## Save a baseline, then compare

```bash
# On the main branch: record a good run
pywrkr https://api.example.com/ -c 100 -d 30 --save-baseline baseline.json

# On a pull request: run again and compare
pywrkr https://api.example.com/ -c 100 -d 30 --baseline baseline.json \
    --fail-on "p95 > +10%" --fail-on "rps < -5%"
```

pywrkr prints a table of the old and new numbers, then one line per rule. The exit code is 3 when a rule fails.

```text
  [FAIL] p95 > +10%: +255.28% exceeded p95 > +10%
  [FAIL] rps < -5%: -72.44% exceeded rps < -5%

  REGRESSION: 2 of 2 rule(s) fired
```

Already have two `--json` files? Compare them without running a test:

```bash
pywrkr compare baseline.json current.json --fail-on "p95 > +10%"
```

## Writing `--fail-on` rules

A rule says when the check **fails**. It looks at the change from the baseline.

| Rule | Fails when |
|------|-----------|
| `p95 > +10%` | p95 rose by more than 10% |
| `rps < -5%` | throughput dropped by more than 5% |
| `p99 > +50ms` | p99 rose by more than 50 ms |
| `error_rate > +0.5` | error rate rose by more than 0.5 percentage points |
| `step:checkout.mean > +20ms` | that step's average latency rose by more than 20 ms |

If a rule cannot be checked, it shows `[UNKNOWN]` and fails. A step name may contain spaces: `step:Step 1: GET /a.p95 > +10%`.

## Keep the baseline up to date

`--baseline` and `--save-baseline` must be **different files**. With the same file the run would be compared with itself, so pywrkr refuses it (exit code 64). The `--json`, `--csv` and `--html-report` files must be different too. Save to a new file, and replace the old one only when the check passes:

```bash
rm -f new.json
pywrkr https://api.example.com/ -c 100 -d 30 \
    --baseline baseline.json --fail-on "p95 > +10%" --save-baseline new.json \
    && mv new.json baseline.json
```

pywrkr does not save a run that was interrupted, where every request failed, where a worker crashed, or where an output file such as `--json` could not be written. In a distributed run, missing workers also stop the save, unless you use `--allow-partial`. It prints `Baseline not saved to FILE: <reason>`. That is why the example deletes `new.json` first.

## Reduce noise

Pass a quoted glob to average several earlier runs:

```bash
pywrkr compare 'baselines/*.json' current.json --fail-on "p95 > +10%"
```

pywrkr warns when the two runs used a different load (for example another `-c` or `-d`). Add `--strict-config` to make that fail.

## Several URLs

With `--url-file`, each endpoint is compared on its own. See [Testing Multiple URLs](Testing-Multiple-URLs).

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | No regression |
| 1 | The run failed, the baseline file was missing, or `--strict-config` found a different load |
| 2 | A `--threshold` failed (wins over 3) |
| 3 | A `--fail-on` rule failed or could not be checked |
| 64 | Wrong command or an invalid file |

`pywrkr compare` exits 64, not 1, when a file is missing.

With a glob that matches no file yet, the first run exits 1 but still saves its results.

## In a pull request

`--compare-format markdown` (or `--format markdown` with `compare`) prints a table you can paste into a comment. The GitHub Action can post it for you:

```yaml
- uses: kurok/pywrkr@v7.0.0
  with:
    url: http://localhost:8080/
    args: -c 50 -d 30
    baseline: perf/baseline.json
    fail-on: |
      p95 > +10%
    comment-pr: "true"   # needs permission pull-requests: write
```

The `baseline` file must exist, and must not be a file that the run writes, such as `save-baseline` or `results-file`. The action refuses the same file before it sends any request. `fail-on` rules need a `baseline`.

Full details: [CI reference](https://github.com/kurok/pywrkr/blob/main/docs/ci.md#baselines).
