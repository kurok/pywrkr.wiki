# Scenarios and Test Data

Hitting one URL over and over tells you little about a real user journey. A **scenario** is a JSON or YAML file listing steps that every virtual user replays in a loop: log in, grab the token, call the API with it.

## A first scenario

YAML files need the `yaml` extra (`pip install "pywrkr[yaml]"`). JSON works without it.

```yaml
name: Login and read profile
steps:
  - name: login
    method: POST
    path: /auth/login
    body: '{"user": "demo", "pass": "demo"}'
    extract:
      token:
        json: "$.access_token"      # pull a value out of the response
  - name: get-profile
    path: /me
    headers:
      Authorization: "Bearer ${token}"   # use it in a later step
    assert_status: 200
```

```bash
pywrkr --scenario flow.yaml -u 100 -d 60 http://localhost:8080
```

The host comes from the URL on the command line, or from a `base_url` in the scenario when no URL is given.

## Extracting values

An `extract` rule names one source:

| Source | Example | Takes |
|--------|---------|-------|
| `json` | `$.data.items[0].id` | A value from the JSON body (simple dotted paths, no wildcards or filters) |
| `header` | `X-Session-Id` | A response header |
| `regex` | `name="csrf" value="([^"]+)"` | Capture group 1 from the body |

Use the value as `${name}` in a step's path, headers or body. Each virtual user has its own variables, reset at the start of every iteration.

If extraction fails, the rest of the iteration is skipped by default. Set `on_extract_failure: continue` or `on_template_error: keep_literal` at the top of the scenario to change that.

## Checking responses

Status codes alone let a test pass while the API returns garbage. Each step can assert more:

```yaml
    assert_status: 200
    assert_body_contains: "email"
    assert_json: { "$.id": 42, "$.email": "*" }   # "*" = must exist
    assert_header: { Content-Type: { regex: "^application/json" } }
    assert_max_latency: 500ms
```

A failed assertion counts the request as one error, and each broken rule shows up by name in the error breakdown.

## Per-step results

Scenario runs report every step separately (count, errors, req/s, p50/p95/p99), because an overall p95 blends fast and slow steps. You can also gate on one step: `--threshold "step:get-profile p95 < 200ms"`.

Give your steps a `name`. A step without one is called `METHOD /path`, with query values hidden (`GET /search?q=<redacted>`), which is awkward to type in a threshold.

## Test data (feeders)

Identical payloads make caches look great and databases look idle. Give each user its own row instead:

```yaml
data:
  users:
    file: users.csv          # header row = column names; or a JSON list of objects
    strategy: unique         # loop | sequential | random | unique
steps:
  - name: login
    method: POST
    path: /auth/login
    body: '{"user": "${users.username}", "pass": "${users.password}"}'
```

Or attach data from the command line: `--data users=users.csv --data-strategy users=unique`.

| Strategy | Behaviour |
|----------|-----------|
| `loop` (default) | Round-robin, wraps forever |
| `sequential` | Round-robin; users stop when rows run out |
| `random` | Random row each iteration |
| `unique` | Each row used once in the whole run; pywrkr refuses to start if there are too few |

## Built-in generators

No data file needed:

| Function | Gives |
|----------|-------|
| `${uuid()}` | A random UUID |
| `${randint(1,100)}` | A random integer (inclusive) |
| `${randstr(12)}` | A random alphanumeric string |
| `${counter()}` / `${counter(name)}` | A run-wide counter from 1 |
| `${now()}` / `${now(unix)}` | ISO 8601 UTC time / epoch seconds |

## Cookies

Each virtual user keeps its own cookie jar, so cookie-based logins work with no extra setup. Use `--no-session-cookies` to turn that off (for example when testing a CDN).

## WebSocket steps

A scenario can mix HTTP steps with `ws:` steps. See [HTTP/2 and WebSockets](HTTP2-and-WebSockets).

## Examples

- [`scenario-correlation.json`](https://github.com/kurok/pywrkr/blob/main/examples/scenario-correlation.json) — extract and reuse a token
- [`scenario-data-driven.json`](https://github.com/kurok/pywrkr/blob/main/examples/scenario-data-driven.json) + [`users.csv`](https://github.com/kurok/pywrkr/blob/main/examples/users.csv) — feeders
- [`scenario-cookie-session.json`](https://github.com/kurok/pywrkr/blob/main/examples/scenario-cookie-session.json) — cookie sessions

Don't want to write a scenario by hand? [Generate one from a HAR or OpenAPI file](Importing-HAR-and-OpenAPI).

Full reference: [README — Scripted Scenarios](https://github.com/kurok/pywrkr#scripted-scenarios).
