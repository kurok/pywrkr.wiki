# Importing HAR and OpenAPI

pywrkr can write a scenario for you from a browser recording or from an API description. The full option lists are in [docs/importing.md](https://github.com/kurok/pywrkr/blob/main/docs/importing.md).

## From a browser recording (HAR)

1. Open Chrome DevTools (F12) and the **Network** tab.
2. Click through your application.
3. Right-click the request list and choose **Save all as HAR with content**.

Then:

```bash
pywrkr har-import recording.har -o scenario.json
pywrkr --scenario scenario.json --think-time 0 -u 10 -c 10 -d 60
```

The pauses from your recording are kept. `--think-time 0` stops pywrkr adding its own 1 second pause to the other steps.

Or make a plain URL list (no headers or request bodies):

```bash
pywrkr har-import recording.har --format url-file -o urls.txt
pywrkr --url-file urls.txt -c 50 -d 30
```

| Option | Does |
|--------|------|
| `--domain api.example.com` | Keep only this host (needed if the recording has several) |
| `--include REGEX` / `--exclude REGEX` | Keep or drop matching URLs, for example analytics |
| `--include-static` | Keep CSS, JavaScript and images (dropped by default) |
| `--preserve-headers` | Keep the recorded headers (default: only `Content-Type`) |
| `--assert-status` | Check each recorded status |
| `--no-think-time` | No pauses from the recording |

Chrome recordings of HTTP/2 sites contain headers such as `:authority`. With `--preserve-headers`, skip them or every request fails:

```bash
pywrkr har-import recording.har --preserve-headers \
  --skip-headers :authority --skip-headers :method \
  --skip-headers :path --skip-headers :scheme -o scenario.json
```

**Check the file for passwords and tokens before you share or commit it.** A recording of a logged-in session contains them. pywrkr warns you, but it can miss some.

## From an OpenAPI description

FastAPI and many other frameworks publish one. pywrkr reads OpenAPI 3.0 and 3.1.

```bash
pywrkr openapi-import openapi.json -o scenario.json
pywrkr openapi-import http://localhost:8000/openapi.json -o scenario.json
```

Only `GET` and `HEAD` are generated. To include writes, list every method you want:

```bash
pywrkr openapi-import openapi.json --method GET --method POST -o scenario.json
```

pywrkr prints what you still need to fill in:

```text
Needs input -- 2 value(s) the spec did not supply. Each is a ${placeholder}; bind them with --data or an earlier extract step:
  - listWidgets: query `cursor` -- required, and the spec gives no example/default/enum
  - getWidget: path `widgetId` -- required, and the spec gives no example/default/enum
```

Before you run the file:

1. Fill the `${...}` values, for example with an [extract step or a data file](Scenarios-and-Test-Data).
2. If `base_url` ends in a path such as `/v1`, add `/v1` to the front of each `path`. pywrkr uses only the host from `base_url`.
3. Check the request bodies. Values like `"string"` are stand-ins.

Then:

```bash
pywrkr https://api.example.com --scenario scenario.json --ssl-verify --think-time 0 -u 10 -c 10 -d 60
```

`--ssl-verify` is needed for `https` when the file sends an `Authorization` header.
