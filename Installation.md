# Installation

## What you need

- **Python 3.11 or newer** — check your version with `python3 --version`
- **pip** — Python's package manager (comes with Python)

## Install pywrkr

The simplest way:

```bash
pip install pywrkr
```

That's it! Now you can run `pywrkr` from your terminal.

## Optional extras

pywrkr has some extra features you can install if you need them:

| Extra | Install | Adds |
|-------|---------|------|
| `tui` | `pip install "pywrkr[tui]"` | Live dashboard during a run (`--live`) |
| `otel` | `pip install "pywrkr[otel]"` | OpenTelemetry export (`--otel-endpoint`) |
| `http2` | `pip install "pywrkr[http2]"` | HTTP/2 backend (`--http2`) |
| `yaml` | `pip install "pywrkr[yaml]"` | YAML scenario files and YAML OpenAPI specs (JSON needs no extra) |
| `pytest` | `pip install "pywrkr[pytest]"` | The pytest plugin's dependency (the plugin itself is always registered) |
| `all` | `pip install "pywrkr[all]"` | All of the above |

Prometheus Pushgateway export (`--prom-remote-write`) needs no extra.

## Container image

The image is published to GitHub Container Registry and Docker Hub:

```bash
docker run --rm ghcr.io/kurok/pywrkr:latest https://example.com -c 10 -d 5
docker run --rm docker.io/ryabikov/pywrkr:latest https://example.com -c 10 -d 5
```

It runs on `amd64` and `arm64` (Apple Silicon included) and already contains the `http2`, `otel`, `tui` and `yaml` extras. Use a version tag such as `4.0.0` or `4.0` instead of `latest` to stay on one release.

To keep a report, mount a directory and work in it. The container runs as user id 10001, which must be able to write there:

```bash
docker run --rm -v "$PWD:/w" -w /w ghcr.io/kurok/pywrkr:latest \
    https://example.com -c 10 -d 5 --json results.json
```

## Verify it works

After installing, run:

```bash
pywrkr --help
```

You should see a list of all available options. If you see this, you're ready to go!

To print the installed version:

```bash
python3 -c "import pywrkr; print(pywrkr.__version__)"
```

## Troubleshooting

**"command not found: pywrkr"** — Try `python3 -m pywrkr` instead, or make sure your Python scripts directory is in your PATH.

**"No module named pywrkr"** — You might have multiple Python versions. Try `pip3 install pywrkr` instead of `pip`.

**`--http2`, `--otel-endpoint`, `--live` or a YAML file is refused because a package is missing** — install the extra that the message names, for example `pip install "pywrkr[http2]"`.

**"No matching distribution" or an old version gets installed** — check `python3 --version`. pywrkr 3.0 and later need Python 3.11.
