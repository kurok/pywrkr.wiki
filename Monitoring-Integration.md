# Monitoring Integration

pywrkr can send benchmark results directly to your monitoring system. This way you can track performance over time, set up alerts, and see results alongside your other metrics.

## OpenTelemetry

OpenTelemetry (OTel) is a standard for sending metrics to monitoring tools like Grafana, Datadog, New Relic, and many others.

### Setup

```bash
# Install pywrkr with OpenTelemetry support
pip install "pywrkr[otel]"
```

### Usage

```bash
pywrkr http://localhost:8080/ \
    --otel-endpoint http://localhost:4318 \
    -c 100 -d 30
```

Point `--otel-endpoint` at your OpenTelemetry collector. The default OTLP/HTTP port is 4318. You can give the base URL (`/v1/metrics` is added when the URL has no path) or the full metrics endpoint.

### What gets exported

These metrics are sent:

| Metric name | What it measures |
|-------------|-----------------|
| `pywrkr.requests.total` | Total number of requests |
| `pywrkr.errors.total` | Total number of errors |
| `pywrkr.requests_per_sec` | Requests per second |
| `pywrkr.latency.p50` | Median latency (ms) |
| `pywrkr.latency.p95` | 95th percentile latency (ms) |
| `pywrkr.latency.p99` | 99th percentile latency (ms) |
| `pywrkr.latency.mean` | Average latency (ms) |
| `pywrkr.latency.max` | Maximum latency (ms) |
| `pywrkr.transfer_bytes_per_sec` | Data transfer rate |
| `pywrkr.duration_sec` | Test duration |

## Prometheus

pywrkr can push metrics to a Prometheus Pushgateway. No extra dependencies needed — it uses Python's built-in HTTP library.

### Usage

```bash
pywrkr http://localhost:8080/ \
    --prom-remote-write http://pushgateway:9091 \
    -c 100 -d 30
```

Metrics are pushed to `{endpoint}/metrics/job/pywrkr`.

### Prometheus metric names

Same data as OTel, but with Prometheus naming:
- `pywrkr_requests_total`
- `pywrkr_errors_total`
- `pywrkr_requests_per_sec`
- `pywrkr_latency_p50_ms`
- `pywrkr_latency_p95_ms`
- etc.

## Live streaming during the run

By default metrics are sent **once, at the end**. For long runs (a 30-minute soak, an autofind ramp) add `--export-interval` to send a snapshot every N seconds:

```bash
pywrkr https://api.example.com/ \
    --otel-endpoint http://collector:4318 --export-interval 10 \
    --tag test=soak --rate 500 -d 1800
```

- Counters (`pywrkr_requests_total`, `pywrkr_errors_total`) stay cumulative, so `rate()` works as usual.
- Percentiles cover only the last interval, so an old spike doesn't distort the current p95.
- Snapshots are labelled `export="interval"`; the closing one `export="final"`. A run stopped with Ctrl-C still sends its final snapshot.
- Works in [distributed mode](Distributed-Testing): only the master exports, and it sends the cluster-wide view, tagged `role=master`.

Useful PromQL:

| Panel | Query |
|-------|-------|
| Throughput | `rate(pywrkr_requests_total[1m])` |
| Error rate | `rate(pywrkr_errors_total[1m]) / rate(pywrkr_requests_total[1m])` |

## When the export fails

The benchmark result is still reported. pywrkr prints a warning, lists the failure under `export_errors` in the JSON, and exits with code **4** if nothing else went wrong. A failed `--export-interval` push counts too, even when the last one succeeded. So code 4 means "the test was fine, check the collector".

## Tags (labels)

Add metadata to your metrics so you can filter and group them:

```bash
pywrkr http://localhost:8080/ \
    --otel-endpoint http://localhost:4318 \
    --tag environment=staging \
    --tag build=v2.1.0 \
    --tag region=us-east-1 \
    --tag test_name=api_stress \
    -c 100 -d 30
```

Tags are attached to all exported metrics. They also appear in JSON output.

### Useful tags

| Tag | Example | Why |
|-----|---------|-----|
| `environment` | staging, production | Compare environments |
| `build` | v2.1.0, git-abc123 | Track performance across releases |
| `region` | us-east-1, eu-west-1 | Compare latency by location |
| `test_name` | api_stress, homepage_load | Identify which test ran |
| `service` | api, web, auth | Track per-service performance |

### Automatic build tag

```bash
# Use git commit hash as build tag
pywrkr http://localhost:8080/ \
    --otel-endpoint http://localhost:4318 \
    --tag build=$(git rev-parse --short HEAD) \
    -c 100 -d 30
```

## Example: Grafana dashboard

If you're sending to Prometheus/Grafana, you can create a dashboard showing:
- p95 latency trend over time (are deployments making things faster or slower?)
- Error rate per build version
- Requests per second comparison across environments

The tag system makes it easy to filter: "show me p95 latency for `environment=staging` grouped by `build`."
