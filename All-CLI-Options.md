# All CLI Options

Every option on one page, one line each. Defaults, allowed values and conflicts are in the [CLI reference](https://github.com/kurok/pywrkr/blob/main/docs/cli-reference.md).

```bash
pywrkr URL [options]
```

## Load

| Option | What it does |
|--------|--------------|
| `-c`, `--connections` | Concurrent connections (default 10) |
| `-d`, `--duration` | Test length in seconds (default 10) |
| `-n`, `--num-requests` | Send exactly this many requests instead of using `-d` |
| `-t`, `--threads` | No effect; accepted so that wrk-style commands work |
| `--timeout` | Seconds per request (default 30) |
| `-u`, `--users` | Simulate this many virtual users; needs `-d` |
| `--ramp-up` | Seconds to start all users (default 0) |
| `--think-time` | Pause between a user's requests (default 1.0; also used by scenarios) |
| `--think-jitter` | Randomness of the pause, 0 to 1 (default 0.5) |
| `--rate` | Target requests per second |
| `--rate-ramp` | Ramp the rate from `--rate` to this value |
| `--traffic-profile` | Shape the rate: `sine`, `step`, `sawtooth`, `square`, `spike`, `business-hours`, `csv:FILE` |
| `--fail-on-rate` | Fail when the achieved rate is below this percent of the target |
| `--url-file` | Test each URL in a file, one after another |

## Autofind

| Option | What it does |
|--------|--------------|
| `--autofind` | Raise users step by step to find the limit |
| `--start-users` | First step (default 10) |
| `--max-users` | Upper limit (default 10000) |
| `--step-multiplier` | Growth per step (default 2.0) |
| `--step-duration` | Seconds per step (default 30) |
| `--max-p95` | Fail a step above this p95, in seconds (default 5.0) |
| `--max-error-rate` | Fail a step above this error percent (default 1.0) |

## Request

| Option | What it does |
|--------|--------------|
| `-m`, `--method` | HTTP method (default GET) |
| `-H`, `--header` | Add a header; `@FILE` reads them from a file |
| `-b`, `--body` | Request body |
| `-p`, `--post-file` | Request body from a file |
| `-A`, `--basic-auth` | `user:pass`; `@FILE` reads it from a file |
| `-C`, `--cookie` | Send a cookie; `@FILE` reads them from a file |
| `--no-session-cookies` | Ignore cookies that the server sets |
| `-R`, `--random-param` | Add a unique parameter to skip caches |

## Connection and TLS

| Option | What it does |
|--------|--------------|
| `-k`, `--keepalive` | Reuse connections (default on) |
| `--no-keepalive` | New connection for each request |
| `--http2` | Use HTTP/2 (needs the `http2` extra) |
| `--follow-redirects` | Follow 3xx answers (default off) |
| `--no-read-body` | Do not read the response body |
| `-l`, `--verify-length` | Count responses whose length differs from the first one (in a scenario: the first one of the same step) |
| `--ssl-verify` | Check server certificates (default off) |
| `--ca-bundle` | Check certificates with this CA file |
| `--allow-insecure-credentials` | Lab only: send credentials without certificate checks |

## Scenarios and data

| Option | What it does |
|--------|--------------|
| `--scenario` | Multi-step test from a JSON or YAML file |
| `--data` | Add a data set, `NAME=FILE` |
| `--data-strategy` | How rows are used: `loop`, `sequential`, `random`, `unique` |

## Output

| Option | What it does |
|--------|--------------|
| `--json` | Save results as JSON |
| `-e`, `--csv` | Save percentiles as CSV |
| `-w`, `--html` | Print an HTML table |
| `--html-report` | Save an HTML report with charts |
| `--live` | Live dashboard (needs the `tui` extra; not for `ws://` targets or `--master`) |
| `--latency-breakdown` | Time per phase |
| `-v`, `--verbosity` | 0 to 4; 3 and 4 log each request (not for `ws://` targets) |

## Pass or fail

| Option | What it does |
|--------|--------------|
| `--threshold`, `--th` | Rule such as `'p95 < 300ms'`; exit 2 when broken |
| `--baseline` | Compare with earlier results |
| `--save-baseline` | Save this run as a future baseline; not saved when the run failed or an output file could not be written |
| `--fail-on` | Rule on the change, such as `'p95 > +10%'`; exit 3 |
| `--strict-config` | Fail when the baseline used a different load |
| `--compare-format` | `table`, `markdown` or `json` |

## Monitoring

| Option | What it does |
|--------|--------------|
| `--tag` | Label the run, `key=value` |
| `--otel-endpoint` | Send metrics to an OpenTelemetry collector |
| `--prom-remote-write` | Send metrics to a Prometheus Pushgateway |
| `--export-interval` | Also send metrics every N seconds during the run (not for `ws://` targets) |

## Distributed

| Option | What it does |
|--------|--------------|
| `--master` | Run the master |
| `--expect-workers` | Number of workers to wait for |
| `--bind` | Master listen address (default 0.0.0.0) |
| `--port` | Master port (default 9220) |
| `--worker` | Run a worker, `HOST:PORT` of the master |
| `--worker-secret` | Shared secret |
| `--worker-wait-timeout` | Seconds the master waits for workers (default 300) |
| `--allow-partial` | Accept a run where some workers returned nothing |

## WebSocket (`ws://`, `wss://`)

| Option | What it does |
|--------|--------------|
| `--ws-message` | Text to send; repeat for more |
| `--ws-message-interval` | Seconds between sends (default 1.0) |
| `--ws-expect-reply` | Measure the reply time |
| `--ws-reply-timeout` | Seconds to wait for a reply (default `--timeout`) |
| `--ws-subprotocol` | Offer a subprotocol |
| `--ws-ping-interval` | Send pings every N seconds |
| `--ws-max-message-size` | Largest frame in bytes (default 4194304) |
| `--ws-close-timeout` | Seconds to wait for the close reply (default 5.0) |
| `--ws-reconnect` | Reopen closed sockets |
| `--ws-reconnect-delay` | Seconds to wait before every reconnect (default 1.0) |

## Subcommands

| Command | What it does | Its options |
|---------|--------------|-------------|
| `pywrkr compare BASELINE CURRENT` | Compare two JSON result files | `--fail-on`, `--format`, `--strict-config` |
| `pywrkr summary RESULTS` | Markdown report from a result file | `--threshold`, `--th`, `--baseline`, `--fail-on`, `--title`, `--target`, `--marker`, `-o`, `--output`, `--github-output` |
| `pywrkr har-import FILE` | Browser recording to scenario | `-o`, `--output`, `--format`, `--name`, `--include-static`, `--domain`, `--include`, `--exclude`, `--preserve-headers`, `--skip-headers`, `--keep-header`, `--no-think-time`, `--think-time-multiplier`, `--assert-status` |
| `pywrkr openapi-import SPEC` | OpenAPI document to scenario | `-o`, `--output`, `--format`, `--name`, `--method`, `--include`, `--exclude`, `--tag`, `--tag-filter`, `--base-url`, `--assert-status`, `--think-time`, `--timeout`, `--ssl-verify`, `--ca-bundle`, `--allow-insecure-credentials` |

Run `pywrkr <command> --help` for each.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | The run failed |
| 2 | A threshold was broken, or autofind found no load that works |
| 3 | A `--fail-on` rule fired or could not be checked |
| 4 | Only the metrics export failed |
| 64 | The command or a file it names is wrong |
| 130 | Stopped by Ctrl-C or SIGTERM |

Details: [Exit codes](https://github.com/kurok/pywrkr/blob/main/docs/cli-reference.md#exit-codes).
