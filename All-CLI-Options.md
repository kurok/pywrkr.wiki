# All CLI Options

Complete reference of every pywrkr command-line option (pywrkr 4.0). `pywrkr --help` prints the same list.

## Basic options

| Flag | Long form | Default | Description |
|------|-----------|---------|-------------|
| | `url` | — | The URL to test. `ws://` / `wss://` switches to [WebSocket mode](HTTP2-and-WebSockets). Optional with `--scenario` if the scenario has a `base_url` |
| `-c` | `--connections` | 10 | Concurrent connections (HTTP/2: concurrent streams; WebSocket: concurrent sockets) |
| `-d` | `--duration` | 10 | Test duration in seconds. Cannot be combined with `-n` |
| `-n` | `--num-requests` | — | Send exactly N requests (ab-style). Cannot be combined with `-d` |
| `-t` | `--threads` | 4 | Number of worker groups |
| `-m` | `--method` | GET | HTTP method |
| | `--timeout` | 30 | Total time allowed per request, in seconds |

## Request options

| Flag | Long form | Description |
|------|-----------|-------------|
| `-H` | `--header` | Custom header, e.g. `-H "Content-Type: application/json"`. Repeatable |
| `-b` | `--body` | Request body string |
| `-p` | `--post-file` | Read request body from a file |
| `-A` | `--basic-auth` | Basic auth as `user:password`. A value without `:` is refused; the password may be empty (`user:`) |
| `-C` | `--cookie` | Cookie as `name=value`, always sent. Repeatable |
| | `--no-session-cookies` | Ignore `Set-Cookie`. By default each virtual user keeps its own cookie jar |
| `-k` | `--keepalive` | Enable HTTP keep-alive (default: on) |
| | `--no-keepalive` | Disable keep-alive. Last flag wins |
| | `--follow-redirects` | Follow 3xx instead of measuring them (default: off, as in wrk/ab) |
| | `--http2` | Use the HTTP/2 backend (needs `pywrkr[http2]`) |
| | `--no-read-body` | Release the connection without reading the body. Opt-in: latency then excludes receiving the body |
| `-l` | `--verify-length` | Check that all responses have the same Content-Length |
| `-R` | `--random-param` | Add a unique `_cb=<uuid>` query parameter to each request (bypass caches) |
| | `--ssl-verify` | Verify TLS certificates (default: off; or `PYWRKR_SSL_VERIFY=1`) |
| | `--ca-bundle` | CA bundle for verification (or `PYWRKR_CA_BUNDLE`) |

## User simulation options

| Flag | Long form | Default | Description |
|------|-----------|---------|-------------|
| `-u` | `--users` | — | Number of virtual users (enables user simulation mode) |
| | `--ramp-up` | 0 | Seconds to gradually start all users (WebSocket: stagger handshakes) |
| | `--think-time` | 1.0 | Pause between requests per user (seconds) |
| | `--think-jitter` | 0.5 | Randomness of think time (0 = exact, 0.5 = ±50%) |

## Scenario options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--scenario` | JSON or YAML scenario file for multi-step flows. See [Scenarios and Test Data](Scenarios-and-Test-Data) |
| | `--data` | Attach a CSV/JSON data set as `NAME=FILE`, used as `${NAME.column}`. Repeatable. Requires `--scenario` |
| | `--data-strategy` | `NAME=STRATEGY`: `loop` (default), `sequential`, `random`, `unique`. Repeatable |

## Rate limiting options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--rate` | Target requests per second |
| | `--rate-ramp` | End rate for a linear ramp (from `--rate` to this value) |
| | `--traffic-profile` | `sine`, `step`, `sawtooth`, `square`, `spike`, `business-hours`, or `csv:file.csv`. Requires `--rate`. See [Traffic Profiles](Traffic-Profiles) |

## Autofind options

| Flag | Long form | Default | Description |
|------|-----------|---------|-------------|
| | `--autofind` | — | Enable auto-ramping mode |
| | `--start-users` | 10 | Starting number of users |
| | `--max-users` | 10000 | Maximum users to try |
| | `--step-duration` | 30 | Duration of each step (seconds) |
| | `--step-multiplier` | 2.0 | Multiply users by this each step |
| | `--max-error-rate` | 1.0 | Fail a step if error rate exceeds this % |
| | `--max-p95` | 5.0 | Fail a step if p95 latency exceeds this (seconds) |

## Output options

| Flag | Long form | Description |
|------|-----------|-------------|
| `-v` | `--verbosity` | 0 or 1 = quiet (default 0), 2 = warnings, 3 = status codes, 4 = headers + body info. Other values are refused |
| `-e` | `--csv` | Save CSV percentile table to file |
| `-w` | `--html` | Print results as an HTML table |
| | `--json` | Save JSON results to file |
| | `--html-report` | HTML report with charts, in one file that also works offline |
| | `--live` | Live TUI dashboard (requires `pywrkr[tui]`) |
| | `--latency-breakdown` | Per-phase latency (DNS, connect, TLS, TTFB, transfer) |

## Threshold and regression options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--threshold` / `--th` | Absolute check, e.g. `"p95 < 300ms"` or `"step:login p95 < 200ms"`. Exit 2 on breach. Repeatable |
| | `--baseline` | Compare with earlier `--json` results (file, or a glob to average). With `--url-file`: one file, compared per endpoint |
| | `--save-baseline` | Write this run's results for a later `--baseline`. Skipped when the run was interrupted or failed. Must not be the same file as `--baseline` or `--json` |
| | `--fail-on` | Regression rule on the delta, e.g. `"p95 > +10%"`. Exit 3 when one fires or cannot be evaluated. Repeatable |
| | `--strict-config` | Exit 1 instead of warning when the baseline used a different load shape |
| | `--compare-format` | `table` (default), `markdown`, `json` |

See [SLO Thresholds for CI](SLO-Thresholds-for-CI) and [Regression Testing](Regression-Testing).

## Multi-URL options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--url-file` | File with one URL per line (optional `METHOD` prefix), tested one after another |

## Monitoring options

| Flag | Long form | Description |
|------|-----------|-------------|
| | `--tag` | Metadata tag as `key=value`. Repeatable |
| | `--otel-endpoint` | OpenTelemetry collector (OTLP/HTTP) base URL or full metrics endpoint |
| | `--prom-remote-write` | Prometheus Pushgateway URL |
| | `--export-interval` | Stream snapshots every N seconds instead of only at the end |

## WebSocket options

Used with a `ws://` or `wss://` target. See [HTTP/2 and WebSockets](HTTP2-and-WebSockets).

| Long form | Default | Description |
|-----------|---------|-------------|
| `--ws-message` | — | Payload to send; repeat to cycle several. Without it the run connects and listens |
| `--ws-message-interval` | 1.0 | Seconds between sends on one socket; 0 = as fast as possible |
| `--ws-expect-reply` | off | Wait for a reply and report round-trip latency |
| `--ws-reply-timeout` | `--timeout` | How long to wait for that reply |
| `--ws-subprotocol` | — | `Sec-WebSocket-Protocol` to offer. Repeatable |
| `--ws-ping-interval` | off | Ping every N seconds to keep idle sockets alive |
| `--ws-max-message-size` | 4194304 | Reject frames larger than this (bytes) |
| `--ws-close-timeout` | 5.0 | Seconds to wait for the peer's close frame |
| `--ws-reconnect` | off | Reopen a socket the server closed |
| `--ws-reconnect-delay` | 1.0 | Pause before reconnecting |

## Distributed mode

See [Distributed Testing](Distributed-Testing).

| Flag | Default | Description |
|------|---------|-------------|
| `--master` | — | Run as master |
| `--expect-workers N` | (required with `--master`) | Number of workers to wait for |
| `--bind HOST` | 0.0.0.0 | Master bind address. Non-loopback needs `--worker-secret` |
| `--port PORT` | 9220 | Master/worker port |
| `--worker HOST:PORT` | — | Run as worker, connecting to the master |
| `--worker-secret SECRET` | — | Shared HMAC secret (or `PYWRKR_WORKER_SECRET`). Required off localhost |
| `--worker-wait-timeout SECONDS` | 300 | How long the master waits for workers (or `PYWRKR_WORKER_WAIT_TIMEOUT`) |
| `--allow-partial` | off | Accept a run where some workers never reported |

## Subcommands

| Command | What it does |
|---------|--------------|
| `pywrkr har-import FILE` | Turn a browser HAR recording into a scenario or URL file. See [Importing HAR and OpenAPI](Importing-HAR-and-OpenAPI) |
| `pywrkr openapi-import SPEC` | Turn an OpenAPI 3.0/3.1 spec (file or URL) into a scenario |
| `pywrkr compare BASELINE CURRENT` | Compare two `--json` result files, with `--fail-on` rules |
| `pywrkr summary RESULTS` | Render a Markdown report with thresholds and baseline verdict (what the GitHub Action uses) |

Each subcommand has its own `--help`.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success: the test completed and all checks passed |
| 1 | The run failed: every request failed, a worker crashed, an output file could not be written, distributed workers were missing, and similar |
| 2 | A `--threshold` was breached (also when the metric was never measured), or `--autofind` found no load that works |
| 3 | Regression: a `--fail-on` rule fired or could not be evaluated |
| 4 | The benchmark was fine, but the OpenTelemetry/Prometheus export failed |
| 64 | The command is wrong: a bad flag, value, threshold or rule, or a missing or invalid file. Nothing was sent |
| 130 | Interrupted (Ctrl-C or SIGTERM). The report and files are still written, marked `interrupted` |

If several apply, the order is 2, then 3, then 1, then 4. Codes 64 and 130 always win.

In CI this means: **2 or 3** = the server is too slow, **64** = fix the command, **1** = look at the run. Full details: [README — Exit codes](https://github.com/kurok/pywrkr#exit-codes).
