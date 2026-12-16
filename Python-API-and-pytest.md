# Python API and pytest

pywrkr is plain Python, so you can run a load test from a script, a notebook, or your test suite — no subprocess, no JSON parsing.

## Running from Python

```python
import pywrkr

result = pywrkr.run("https://api.example.com/health", connections=50, duration=30)

print(f"{result.requests_per_sec:,.0f} req/s, p95 {result.percentiles.p95 * 1000:.0f} ms")
assert result.error_rate < 1.0
```

- Any CLI option works as a keyword: `headers=`, `users=`, `rate=`, `tags=`, …
- Nothing is printed and nothing calls `exit()`. Thresholds come back as verdicts:

```python
result = pywrkr.run(url, duration=30, thresholds=["p95 < 300ms", "error_rate < 1%"])
if result.exit_code:
    raise SystemExit(result.exit_code)   # same code the CLI would use
```

Use `exit_code` for the final verdict, not `passed`. `passed` looks at thresholds only, so it is `True` even when every request failed. `exit_code` also covers that, and crashed workers (`result.crashed_workers`).

- Inside an existing event loop, use `await pywrkr.arun(...)` (`run()` refuses to run inside a loop).
- For scenarios: `pywrkr.Config(url=..., users=100, scenario=pywrkr.load_scenario("flow.yaml"))`, then `result.steps["checkout"]["p95"]`.
- `result.to_dict()` is exactly what `--json` writes, so it works with `pywrkr compare`.

- A bad URL raises `ValueError` before anything is sent: it needs `http://` or `https://`, a host and a valid port. A bad CA bundle raises `CABundleError`.

Latencies are in **seconds**; `error_rate` is a **percentage**.

Example script: [`examples/library_usage.py`](https://github.com/kurok/pywrkr/blob/main/examples/library_usage.py).

## pytest plugin

Installing pywrkr registers a pytest plugin. Mark a test, or use the fixture:

```python
import pytest

@pytest.mark.pywrkr(url="/health", connections=20, duration=10,
                    thresholds=["p95 < 200ms", "error_rate < 1%"])
def test_health_meets_slo(pywrkr_result):
    assert 200 in pywrkr_result.status_codes

def test_search_budget(pywrkr_bench):
    result = pywrkr_bench("/api/search?q=widget", connections=50, duration=15)
    assert result.percentiles.p95 < 0.5
```

```ini
# pytest.ini
[pytest]
pywrkr_base_url = http://localhost:8080
pywrkr_duration = 10
pywrkr_connections = 20
```

**Benchmarks are skipped unless you ask for them** — they put real load on a server:

```bash
pytest -p no:xdist -m pywrkr --pywrkr-run                         # run them
pytest -p no:xdist -m pywrkr --pywrkr-run --pywrkr-json perf/     # also save JSON per test
```

- A benchmark in which every request failed shows `FAIL` in the summary table, but `pywrkr_bench` never fails a test by itself. Assert on what matters, for example `assert result.exit_code == 0`.
- Put `--pywrkr-run` in your performance CI job, not in `addopts`.
- pytest-xdist is refused together with `--pywrkr-run`: parallel tests would load the server at the same time and skew every number.
- `--pywrkr-json DIR` output feeds straight into `pywrkr compare` — see [Regression Testing](Regression-Testing).

Example: [`examples/test_perf_example.py`](https://github.com/kurok/pywrkr/blob/main/examples/test_perf_example.py). Full reference: README — [Library usage](https://github.com/kurok/pywrkr#library-usage), [pytest Integration](https://github.com/kurok/pywrkr#pytest-integration).
