# Importing HAR and OpenAPI

pywrkr can write a scenario for you from a browser recording or from an API description. The full option lists are in [docs/importing.md](https://github.com/kurok/pywrkr/blob/main/docs/importing.md).

## From a browser recording (HAR)

1. Open Chrome DevTools (F12) and the **Network** tab.
2. Click through your application.
3. Right-click the request list and choose **Save all as HAR with content**.

Then:

```bash
pywrkr har-import recording.har -o scenario.json
pywrkr --scenario scenario.json -u 10 -c 10 -d 60
```

The pauses from your recording are kept. Steps without a recorded pause do not wait.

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
| `--assert-status` | Check each recorded status, but not a 304 or 206 whose request header is not in the file |
| `--no-think-time` | No pauses from the recording. The run then uses `--think-time` (1 second by default) |

Chrome recordings of HTTP/2 sites contain headers such as `:authority`. pywrkr always leaves them out.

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
Needs input -- 2 value(s) the spec did not supply. Each is a ${placeholder}; set it with an earlier `extract` step, or change it to `${set.column}` and add a data set with --data:
  - listWidgets: query `cursor` -- required, and the spec gives no example/default/enum
  - getWidget: path `widgetId` -- required, and the spec gives no example/default/enum
```

Before you run the file:

1. Fill the `${...}` values with an [extract step](Scenarios-and-Test-Data). To use a data file, change the name to `${set.column}` first.
2. Check the request bodies. Values like `"string"` are stand-ins.

Then:

```bash
pywrkr https://api.example.com --scenario scenario.json --ssl-verify --think-time 0 -u 10 -c 10 -d 60
```

`--ssl-verify` is needed for `https` when the file sends an `Authorization` header.
