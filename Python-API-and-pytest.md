# Python API and pytest

pywrkr is plain Python, so you can run a load test from a script, a notebook or your test suite.

## Run from Python

```python
import pywrkr

result = pywrkr.run("https://api.example.com/health", connections=50, duration=30)

print(f"{result.requests_per_sec:,.0f} req/s, p95 {result.percentiles.p95 * 1000:.0f} ms")
assert result.error_rate < 1.0
```

Latencies are in **seconds**. `error_rate` is a **percentage**. Most CLI settings have a keyword, such as `headers=`, `users=`, `rate=` or `tags=`.

pywrkr prints no report and never exits your program. To check limits:

```python
result = pywrkr.run(url, duration=30, thresholds=["p95 < 300ms", "error_rate < 1%"])
if result.exit_code:
    raise SystemExit(result.exit_code)   # same code the CLI would use
```

Use `exit_code` for the final answer. `passed` checks thresholds only, so it is `True` even when every request failed.

Inside `async` code, use `await pywrkr.arun(...)`.

To run an exact number of requests, pass `duration=None` with `num_requests=1000`. Without it, the run also stops after 10 seconds. Always pass a positive `duration`.

## Use it in pytest

```bash
pip install "pywrkr[pytest]"
```

Create `pytest.ini`:

```ini
[pytest]
pywrkr_base_url = http://localhost:8080
pywrkr_duration = 10
pywrkr_connections = 20
```

Create `test_perf.py`:

```python
import pytest

@pytest.mark.pywrkr(url="/health", thresholds=["p95 < 200ms", "error_rate < 1%"])
def test_health_meets_slo(pywrkr_result):
    assert 200 in pywrkr_result.status_codes

def test_search_budget(pywrkr_bench):
    result = pywrkr_bench("/api/search?q=widget")
    assert result.percentiles.p95 < 0.5
    assert result.exit_code == 0
```

Run it:

```bash
pytest -p no:xdist --pywrkr-run test_perf.py
```

Without `--pywrkr-run`, these tests are skipped, because they put real load on a server. After the run you see a table:

```text
============================== pywrkr benchmarks ===============================
Test                    Requests      Req/s        p50        p95        p99   Errors  Verdict
----------------------------------------------------------------------------------------------
test_health_meets_slo      3,890    1,942.9     2.52ms     2.85ms     3.06ms    0.00%  FAIL
                         breached: p95 < 1ms
test_search_budget         3,895    1,946.6     2.52ms     2.86ms     3.09ms    0.00%  PASS
```

(This sample used a very strict `p95 < 1ms` limit.)

Good to know:

- A test with the `pywrkr` mark fails on a broken threshold, or when every request fails.
- `pywrkr_bench` never fails a test by itself, so add your own `assert`.
- You cannot run benchmarks in parallel with pytest-xdist.
- `--pywrkr-json perf/` saves one JSON file per test. Each file name ends with a short hash that is the same in every run. Compare them with [`pywrkr compare`](Regression-Testing).

Full reference: [Python API and pytest](https://github.com/kurok/pywrkr/blob/main/docs/python-api.md).
