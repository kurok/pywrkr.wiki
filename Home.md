# pywrkr wiki

pywrkr tests how your website or API behaves under load. It sends many requests and then tells you:

- how many requests per second your server handled
- how long the responses took
- how many requests failed

These pages are step-by-step guides for **pywrkr 7.0**. For every option and every detail, see the [reference documentation](https://github.com/kurok/pywrkr/blob/main/docs/README.md).

New here? Start with [Installation](Installation), then [Your First Test](Your-First-Test). Coming from an older version? Read [Upgrading](Upgrading) first.

## Start

| Page | What you learn |
|------|----------------|
| [Installation](Installation) | Install with pip or use the container image |
| [Your First Test](Your-First-Test) | Run a test and read the report |
| [Basic Examples](Basic-Examples) | Commands for common cases |
| [Upgrading](Upgrading) | What to check when you move to a new major version |

## Shape the load

| Page | What you learn |
|------|----------------|
| [Simulating Real Users](Simulating-Real-Users) | Virtual users, think time and ramp-up |
| [Rate Limiting](Rate-Limiting) | Send a fixed or rising number of requests per second |
| [Traffic Profiles](Traffic-Profiles) | Waves, spikes, daily patterns and recorded traffic |
| [Finding Server Limits](Finding-Server-Limits) | Let pywrkr search for the highest load your server sustains |
| [Testing Multiple URLs](Testing-Multiple-URLs) | Test a list of endpoints from a file |
| [Distributed Testing](Distributed-Testing) | Generate load from several machines |

## Build realistic tests

| Page | What you learn |
|------|----------------|
| [Scenarios and Test Data](Scenarios-and-Test-Data) | Log in, reuse a token, check responses, give each user its own data |
| [Importing HAR and OpenAPI](Importing-HAR-and-OpenAPI) | Create a scenario from a browser recording or an API document |
| [HTTP/2 and WebSockets](HTTP2-and-WebSockets) | Test HTTP/2 servers and `ws://` or `wss://` endpoints |

## Use the results

| Page | What you learn |
|------|----------------|
| [Output Formats](Output-Formats) | Save results as JSON, CSV or HTML |
| [SLO Thresholds for CI](SLO-Thresholds-for-CI) | Fail a build when a limit such as `p95 < 300ms` is broken |
| [Regression Testing](Regression-Testing) | Compare a run with an earlier one, also in GitHub Actions |
| [Python API and pytest](Python-API-and-pytest) | Run load tests from Python and from your test suite |
| [Monitoring Integration](Monitoring-Integration) | Send metrics to OpenTelemetry or Prometheus |
| [All CLI Options](All-CLI-Options) | A short list of every option |

Only test systems that you own or have permission to test.
