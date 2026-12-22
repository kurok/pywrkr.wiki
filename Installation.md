# Installation

How to get pywrkr onto your machine. The full reference is [installation.md](https://github.com/kurok/pywrkr/blob/main/docs/installation.md).

## What you need

- **Python 3.11 or newer.** Check with `python3 --version`.
- **pip**, which comes with Python.

## Install

```bash
pip install pywrkr
```

## Check that it works

```bash
pywrkr --help
```

You see the list of options. To print the version (there is no `--version` option):

```bash
python3 -c "import pywrkr; print(pywrkr.__version__)"
```

## Extras

Install an extra only when you need the feature. The quotes matter in some shells.

| Install | You get |
|---------|---------|
| `pip install "pywrkr[tui]"` | Live dashboard (`--live`) |
| `pip install "pywrkr[otel]"` | OpenTelemetry export (`--otel-endpoint`) |
| `pip install "pywrkr[http2]"` | HTTP/2 (`--http2`) |
| `pip install "pywrkr[yaml]"` | YAML scenario files and YAML OpenAPI specs |
| `pip install "pywrkr[pytest]"` | pytest, for the [pytest plugin](Python-API-and-pytest) |
| `pip install "pywrkr[all]"` | All of the above |

JSON files and Prometheus export need no extra.

## Run it with Docker instead

```bash
docker run --rm ghcr.io/kurok/pywrkr:latest https://api.example.com/ -c 10 -d 5
```

The same image is on Docker Hub as `docker.io/ryabikov/pywrkr`. It runs on `amd64` and `arm64`, and it already has the `http2`, `otel`, `tui` and `yaml` extras. Use a version tag such as `6.0.0` or `5.0` to stay on one release.

To keep a report, mount a folder. The container runs as user id 10001, so that user must be able to write to the folder.

```bash
docker run --rm -v "$PWD:/w" -w /w ghcr.io/kurok/pywrkr:latest \
    https://api.example.com/ -c 10 -d 5 --json results.json
```

To test a server on your own machine from Docker, `localhost` does not work. On Linux add `--network host`. On Docker Desktop use `http://host.docker.internal:8080/`.

## Problems

| What you see | What to do |
|--------------|------------|
| `command not found: pywrkr` | Run `python3 -m pywrkr`, or add Python's scripts folder to your `PATH` |
| `No module named pywrkr` | pip installed into another Python. Run `python3 -m pip install pywrkr` |
| `--http2`, `--live`, `--otel-endpoint` or a YAML file is refused | Install the extra that the message names |
| pip installs an old version | Your Python is older than 3.11 |

Next: [Your First Test](Your-First-Test).
