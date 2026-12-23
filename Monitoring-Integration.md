# Monitoring Integration

pywrkr can send results to your monitoring system, so you can draw charts and set alerts. It supports OpenTelemetry and the Prometheus Pushgateway. The full details are in the [metrics export reference](https://github.com/kurok/pywrkr/blob/main/docs/observability.md).

## OpenTelemetry

```bash
pip install "pywrkr[otel]"
pywrkr http://localhost:8080/ -c 100 -d 30 --otel-endpoint http://localhost:4318
```

`http://localhost:4318` is your OpenTelemetry collector (OTLP over HTTP). If nothing listens there, pywrkr prints a warning and exits with code 4.

The metrics have names such as `pywrkr.requests.total`, `pywrkr.errors.total`, `pywrkr.requests_per_sec` and `pywrkr.latency.p95`. Latency is in milliseconds.

## Prometheus Pushgateway

No extra install is needed.

```bash
pywrkr http://localhost:8080/ -c 100 -d 30 --prom-remote-write http://pushgateway:9091
```

The metrics have names such as `pywrkr_requests_total`, `pywrkr_requests_per_sec` and `pywrkr_latency_p95_ms`.

Two things to know:

- The option is called `--prom-remote-write`, but it needs a **Pushgateway**. It does not work with the remote-write endpoint of a Prometheus server.
- The gateway keeps only the **last** push. A second run replaces the first one there. Prometheus still has what it already scraped.

## Watch a long test live

Without this option, metrics are sent once, at the end.

```bash
pywrkr http://localhost:8080/ -c 50 -d 1800 --prom-remote-write http://pushgateway:9091 --export-interval 10
```

- pywrkr sends a snapshot every 10 seconds, labelled `export="interval"`.
- Request and error totals keep growing. Latency and requests per second describe the last 10 seconds only.
- Snapshots also carry `pywrkr_active_users` (runs with `-u`) and `pywrkr_target_rate` (runs with `--rate`).
- If you press Ctrl-C, the last numbers are still sent.

At the end you see a line like this:

```text
  Streaming export: 3 snapshot(s) exported
```

## Label your runs with tags

```bash
pywrkr http://localhost:8080/ -d 30 \
    --otel-endpoint http://localhost:4318 \
    --tag environment=staging \
    --tag build="$(git rev-parse --short HEAD)"
```

Tags become labels on every metric and appear in the JSON file. Use letters, digits and `_` in tag names. The Pushgateway export drops a name such as `build-id`.

## Passwords for the endpoint

```bash
pywrkr http://localhost:8080/ -d 30 --prom-remote-write "http://$PUSH_USER:$PUSH_PASSWORD@pushgateway:9091"
```

Special characters in the password must be percent-encoded (`@` is `%40`). pywrkr removes the password from its messages and reports.

For an OpenTelemetry API key, use the standard variable:

```bash
export OTEL_EXPORTER_OTLP_HEADERS="x-api-key=$OTEL_API_KEY"
pywrkr http://localhost:8080/ -d 30 --otel-endpoint http://localhost:4318
```

## When the export fails

Your test results are still printed. You see a warning like this, and the exit code is **4** if nothing else went wrong:

```text
  WARNING: metrics export failed (prometheus http://127.0.0.1:9): <urlopen error [Errno 61] Connection refused>
```

Check that:

- the address and port are right;
- the URL is the final one (pywrkr does not follow redirects);
- the Pushgateway URL has no `?query` part.

## Example Grafana queries (Pushgateway)

| Panel | Query |
|-------|-------|
| Requests per second | `pywrkr_requests_per_sec{export="interval"}` |
| Error ratio | `rate(pywrkr_errors_total{export="interval"}[1m]) / rate(pywrkr_requests_total{export="interval"}[1m])` |
| p95 latency (ms) | `pywrkr_latency_p95_ms{export="interval"}` |

These show data while a test with `--export-interval` runs. Through OpenTelemetry the names are slightly different; see the [query reference](https://github.com/kurok/pywrkr/blob/main/docs/observability.md#grafana-queries).

## Distributed tests

Only the master sends metrics, with the numbers of all workers together. See [Distributed Testing](Distributed-Testing).
