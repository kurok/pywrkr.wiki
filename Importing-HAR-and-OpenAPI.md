# Importing HAR and OpenAPI

You don't have to write scenarios by hand. pywrkr can build one from a browser recording or from an API spec.

## From a browser recording (HAR)

1. Open Chrome DevTools (F12) → **Network** tab
2. Click through your application
3. Right-click the request list → **Save all as HAR with content**

Then:

```bash
# HAR -> scenario
pywrkr har-import recording.har -o scenario.json
pywrkr --scenario scenario.json -u 100 -d 60

# HAR -> URL list, for --url-file mode
pywrkr har-import recording.har --format url-file -o urls.txt
pywrkr --url-file urls.txt -c 50 -d 30
```

Only HTTP and HTTPS requests are imported. WebSocket and FTP entries in the recording are skipped, and pywrkr says how many.

Useful options:

| Option | Does |
|--------|------|
| `--domain api.example.com` | Keep only requests to this host (a port is allowed: `host:8443`) |
| `--include REGEX` / `--exclude REGEX` | Keep or drop URLs matching a regex (repeatable; e.g. drop analytics) |
| `--include-static` | Keep CSS, JS and images (dropped by default) |
| `--preserve-headers` | Keep the recorded request headers (default: only Content-Type) |
| `--assert-status` | Add a status check from each recorded response |
| `--think-time-multiplier X` / `--no-think-time` | Scale or remove the pauses taken from the recording |

## From an OpenAPI spec

For APIs there is often no browser flow, but there is a spec — FastAPI and most frameworks publish one.

```bash
# From a file (JSON, or YAML with pywrkr[yaml]; OpenAPI 3.0/3.1)
pywrkr openapi-import openapi.json -o scenario.json

# Straight from a running app
pywrkr openapi-import http://localhost:8000/openapi.json -o scenario.json

# Filter, and opt in to methods that change data
pywrkr openapi-import spec.yaml --include '/api/v2' --exclude '/admin' \
       --method GET --method POST --tag public \
       --base-url https://staging.example.com --assert-status -o scenario.json
```

Only GET and HEAD operations are generated unless you name more with `--method` — load-testing a DELETE endpoint should be a deliberate choice. Values the spec doesn't supply become `${placeholder}` variables, listed at the end of the output, so fill them in (or attach a data set) before running.

Review the generated file before running it — especially path parameters and request bodies — then see [Scenarios and Test Data](Scenarios-and-Test-Data) to add extraction, assertions or test data.

Full option lists: `pywrkr har-import --help`, `pywrkr openapi-import --help`, and the README sections [HAR Import](https://github.com/kurok/pywrkr#har--browser-recording-import) and [OpenAPI Import](https://github.com/kurok/pywrkr#openapi-import).
