# All CLI Options

Complete reference of every pywrkr command-line option.

## Basic options

| Flag | Long form | Default | Description |
|------|-----------|---------|-------------|
| | `url` | (required) | The URL to test |
| `-c` | `--connections` | 10 | Number of concurrent connections |
| `-d` | `--duration` | 10 | Test duration in seconds |
| `-n` | `--num-requests` | — | Send exactly N requests (overrides `-d`) |
| `-t` | `--threads` | 4 | Number of worker groups |
| `-m` | `--method` | GET | HTTP method: GET, POST, PUT, DELETE, PATCH, HEAD |
| | `--timeout` | 30 | Request timeout in seconds |

## Request options

| Flag | Long form | Description |
|------|-----------|-------------|
| `-H` | `--header` | Custom header (e.g., `-H "Content-Type: application/json"`). Can be used multiple times. |
| `-b` | `--body` | Request body string |
| `-p` | `--post-file` | Read request body from a file |
| `-A` | `--basic-auth` | Basic auth as `user:password` |
| `-C` | `--cookie` | Cookie as `name=value`. Can be used multiple times. |
| `-k` | `--keepalive` | Enable HTTP keep-alive (default: on) |
| | `--no-keepalive` | Disable HTTP keep-alive |
| `-l` | `--verify-length` | Check that all responses have the same Content-Length |
| `-R` | `--random-param` | Add unique query parameter to each request (bypass caches) |

## User simulation options

| Flag | Long form | Default | Description |
|------|-----------|---------|-------------|
| `-u` | `--users` | — | Number of virtual users (enables user simulation mode) |
| | `--ramp-up` | 0 | Seconds to gradually start all users |
| | `--think-time` | 1.0 | Pause between requests per user (seconds) |
| | `--think-jitter` | 0.5 | Randomness of think time (0 = exact, 1 = 0-200% of think time) |

## Rate limiting options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--rate` | Target requests per second |
| | `--rate-ramp` | End rate for linear ramp (start from `--rate`, end at this value) |
| | `--traffic-profile` | Traffic shaping profile: `sine`, `step`, `sawtooth`, `square`, `spike`, `business-hours`, or `csv:file.csv`. See [Traffic Profiles](Traffic-Profiles). Requires `--rate`. |

## Autofind options

| Flag | Long form | Default | Description |
|------|-----------|---------|-------------|
| | `--autofind` | — | Enable auto-ramping mode |
| | `--start-users` | 10 | Starting number of users |
| | `--max-users` | 10000 | Maximum users to try |
| | `--step-duration` | 30 | Duration of each test step (seconds) |
| | `--step-multiplier` | 2.0 | Multiply users by this each step |
| | `--max-error-rate` | 1.0 | Fail step if error rate exceeds this % |
| | `--max-p95` | 5.0 | Fail step if p95 latency exceeds this (seconds) |

## Output options

| Flag | Long form | Description |
|------|-----------|-------------|
| `-v` | `--verbosity` | Output detail: 0=quiet, 2=warnings, 3=status codes, 4=full |
| `-e` | `--csv` | Save CSV percentile table to file |
| `-w` | `--html` | Print results as HTML table |
| | `--json` | Save JSON results to file |
| | `--html-report` | Generate interactive Gatling-style HTML report to file |
| | `--live` | Show live TUI dashboard during benchmark (requires `pywrkr[tui]`) |
| | `--latency-breakdown` | Show per-phase latency (DNS, connect, TLS, TTFB, transfer) |

## Threshold options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--threshold` / `--th` | SLO check (e.g., `"p95 < 300ms"`). Exit code 2 on breach. Can be used multiple times. |

## Multi-URL options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--url-file` | File with one URL per line to test sequentially |

## Monitoring options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--tag` | Metadata tag as `key=value`. Can be used multiple times. |
| | `--otel-endpoint` | Send metrics to OpenTelemetry collector (OTLP/HTTP) |
| | `--prom-remote-write` | Push metrics to Prometheus Pushgateway |

## Scenario options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--scenario` | Path to a JSON or YAML scenario file for multi-step tests |

## Distributed mode

### Master

```bash
pywrkr <url> --master --expect-workers N [--bind HOST] [--port PORT]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--master` | — | Enable master mode |
| `--expect-workers` | (required) | Number of workers to wait for |
| `--bind` | 0.0.0.0 | Address to bind to |
| `--port` | 9220 | Port to listen on |

### Worker

```bash
pywrkr --worker HOST:PORT
```

| Flag | Description |
|------|-------------|
| `--worker` | Connect to master at `HOST:PORT` |

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success — test completed, all thresholds passed |
| 1 | Error — something went wrong (bad arguments, connection failed, etc.) |
| 2 | Threshold breach — test completed but one or more thresholds failed |
