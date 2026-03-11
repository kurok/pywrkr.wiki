# Installation

## What you need

- **Python 3.10 or newer** — check your version with `python3 --version`
- **pip** — Python's package manager (comes with Python)

## Install pywrkr

The simplest way:

```bash
pip install pywrkr
```

That's it! Now you can run `pywrkr` from your terminal.

## Optional extras

pywrkr has some extra features you can install if you need them:

### Live dashboard (pretty real-time display)

```bash
pip install pywrkr[tui]
```

This gives you a nice live updating table while your test runs, showing requests per second, errors, and progress in real time.

### Monitoring export (OpenTelemetry)

```bash
pip install pywrkr[otel]
```

This lets you send your test results to monitoring tools like Grafana, Jaeger, or any OpenTelemetry-compatible system.

### Install everything

```bash
pip install pywrkr[all]
```

## Verify it works

After installing, run:

```bash
pywrkr --help
```

You should see a list of all available options. If you see this, you're ready to go!

## Troubleshooting

**"command not found: pywrkr"** — Try `python3 -m pywrkr` instead, or make sure your Python scripts directory is in your PATH.

**"No module named pywrkr"** — You might have multiple Python versions. Try `pip3 install pywrkr` instead of `pip`.
