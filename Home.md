# Welcome to pywrkr

**pywrkr** is a tool that helps you test how fast your website or API can handle traffic. Think of it like a stress test for your server.

You send a bunch of requests to your server, and pywrkr tells you:
- How many requests per second your server handled
- How fast (or slow) each response was
- Whether any requests failed

This wiki covers **pywrkr 4.0**. Coming from an older version? Read [Upgrading](Upgrading) first: several exit codes changed. The [README](https://github.com/kurok/pywrkr#readme) is the full reference; these pages are task-oriented how-tos.

## Quick Navigation

### Getting started

| Page | What you'll learn |
|------|-------------------|
| [Installation](Installation) | How to install pywrkr (pip, extras, container image) |
| [Your First Test](Your-First-Test) | Run your very first benchmark in 2 minutes |
| [Basic Examples](Basic-Examples) | Common use cases with copy-paste commands |
| [Upgrading](Upgrading) | What changed in 3.0 and 4.0, and what to check in your scripts |

### Shaping the load

| Page | What you'll learn |
|------|-------------------|
| [Testing Multiple URLs](Testing-Multiple-URLs) | Test many endpoints at once from a file |
| [Simulating Real Users](Simulating-Real-Users) | Make your test look like real people browsing |
| [Scenarios and Test Data](Scenarios-and-Test-Data) | Multi-step flows: login, extract a token, use it; per-user data rows |
| [Importing HAR and OpenAPI](Importing-HAR-and-OpenAPI) | Generate a scenario from a browser recording or an API spec |
| [Rate Limiting](Rate-Limiting) | Control exactly how many requests per second to send |
| [Traffic Profiles](Traffic-Profiles) | Shape traffic with sine waves, spikes, CSV replay, and more |
| [HTTP/2 and WebSockets](HTTP2-and-WebSockets) | Test HTTP/2 edges and `ws://` / `wss://` endpoints |
| [Finding Server Limits](Finding-Server-Limits) | Automatically discover your server's maximum capacity |
| [Distributed Testing](Distributed-Testing) | Run tests from multiple machines at once |

### Results and CI

| Page | What you'll learn |
|------|-------------------|
| [Output Formats](Output-Formats) | Save results as JSON, CSV, or HTML |
| [SLO Thresholds for CI](SLO-Thresholds-for-CI) | Absolute pass/fail checks (`p95 < 300ms`) |
| [Regression Testing](Regression-Testing) | Compare against a baseline, `pywrkr compare`, the GitHub Action |
| [Python API and pytest](Python-API-and-pytest) | Call pywrkr from Python; performance tests in your pytest suite |
| [Monitoring Integration](Monitoring-Integration) | Send results to Prometheus or OpenTelemetry, live or at the end |
| [All CLI Options](All-CLI-Options) | Every flag, subcommand and exit code |

## What does pywrkr mean?

It's short for "Python Worker" — a Python-based HTTP benchmarking tool inspired by [wrk](https://github.com/wg/wrk) and [Apache ab](https://httpd.apache.org/docs/current/programs/ab.html).
