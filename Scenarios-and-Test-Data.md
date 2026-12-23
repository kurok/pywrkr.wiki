# Scenarios and Test Data

Hitting one URL again and again tells you little about a real user journey. A **scenario** is a JSON or YAML file with a list of steps. Every virtual user runs the steps in a loop: log in, take the token, call the API with it.

The full reference is [docs/scenarios.md](https://github.com/kurok/pywrkr/blob/main/docs/scenarios.md).

## Your first scenario

YAML files need the `yaml` extra (`pip install "pywrkr[yaml]"`). JSON works without it.

Save this as `flow.yaml`:

```yaml
name: Login and read profile
steps:
  - name: login
    method: POST
    path: /auth/login
    body: {"user": "demo", "pass": "demo"}
    extract:
      token:
        json: "$.access_token"      # take a value from the response
  - name: get-profile
    path: /me
    headers:
      Authorization: "Bearer ${token}"   # use it in a later step
    assert_status: 200
```

```bash
pywrkr http://localhost:8080 --scenario flow.yaml -u 10 -c 10 -d 60
```

`-u 10` is 10 virtual users. `-c 10` gives each one a connection. The report ends with a row per step:

```text
  PER-STEP BREAKDOWN
    Step            Count   Errors      Req/s         p50         p95         p99         Max
    -----------  --------  -------  ---------  ----------  ----------  ----------  ----------
    login               4        0        1.3    909.00us      1.23ms      1.23ms      1.23ms
    get-profile         2        0        0.7    519.00us    525.00us    525.00us    525.00us
```

Things that often surprise people:

- Each user waits about **1 second after every step** unless you say otherwise. Use `--think-time 0` for no waiting, or `think_time: 0` in the file.
- Only the host and port of the URL are used. If your API lives under `/v1`, write `/v1/...` in each `path`.
- An unknown or misspelled key is refused with exit code 64. For a note, use `description` or a key that starts with `_`.
- An answer of 404 or 500 is an error, unless the step expects it with `assert_status`.
- For an `https` target with an `Authorization` header, add `--ssl-verify`.

## Taking values from a response

An `extract` rule names one source:

| Source | Example | Takes |
|--------|---------|-------|
| `json` | `$.data.items[0].id` | A value from the JSON body |
| `header` | `X-Session-Id` | A response header (upper and lower case do not matter) |
| `regex` | `name="csrf" value="([^"]+)"` | The first group of a match in the body |

Use the value as `${name}` in a later step's path, headers or body. Each user has its own values, cleared at the start of every loop.

If a value is missing, the rest of that loop is skipped. You can change this with `on_extract_failure: continue`.

## Checking responses

A status code alone can hide wrong data. Add checks to a step:

```yaml
    assert_status: 200
    assert_body_contains: "email"
    assert_json: {"$.id": 42, "$.email": "*"}   # "*" = must exist
    assert_header: {Content-Type: {regex: "^application/json"}}
    assert_max_latency: 500ms
```

A failed check counts the request as one error, and the error list names the broken rule. A 4xx or 5xx status that `assert_status` expects is not an error.

## Different data for each user

Identical requests make caches look great and databases look idle. Put your test users in `users.csv`:

```text
username,password
alice,s3cret-a
bob,s3cret-b
```

```yaml
data:
  users:
    file: users.csv
    strategy: loop
steps:
  - name: login
    method: POST
    path: /auth/login
    body: {"user": "${users.username}", "pass": "${users.password}"}
```

Or attach the file from the command line: `--data users=users.csv --data-strategy users=random`.

| Strategy | Behaviour |
|----------|-----------|
| `loop` (default) | Rows in order, then again from the start |
| `random` | A random row each time |
| `sequential` | Each row once; users stop when rows run out |
| `unique` | Like `sequential`, and the run is refused if there are too few rows for the users (`-u`, or `-c` without `-u`) |

`--data` uses `loop` unless you also give `--data-strategy`.

## Generated values

No file needed:

| Function | Gives |
|----------|-------|
| `${uuid()}` | A random UUID |
| `${randint(1,100)}` | A random whole number |
| `${randstr(12)}` | A random string of letters and digits |
| `${counter()}` or `${counter(orders)}` | 1, 2, 3, ... across all users |
| `${now()}` or `${now(unix)}` | The current time |

## Cookies

Each virtual user keeps its own cookies, so cookie logins need no extra setup. `--no-session-cookies` turns this off. `session: fresh_per_iteration` in the file makes every loop a new visitor.

## WebSocket steps

A scenario can mix HTTP steps with `ws:` steps. See [HTTP/2 and WebSockets](HTTP2-and-WebSockets). `assert_*` checks are refused on `ws:` steps; use `expect_message_contains`.

## Limits for one step

```bash
pywrkr http://localhost:8080 --scenario flow.yaml -u 10 -c 10 -d 60 --threshold "step:get-profile p95 < 200ms"
```

Give each step a `name`. A step without one is called like `Step 2: GET /me`.

## Examples

- [scenario-correlation.json](https://github.com/kurok/pywrkr/blob/main/examples/scenario-correlation.json): take a token and reuse it
- [scenario-data-driven.json](https://github.com/kurok/pywrkr/blob/main/examples/scenario-data-driven.json) with [users.csv](https://github.com/kurok/pywrkr/blob/main/examples/users.csv): test data
- [scenario-cookie-session.json](https://github.com/kurok/pywrkr/blob/main/examples/scenario-cookie-session.json): cookie login

Do not want to write a scenario by hand? [Generate one from a HAR or OpenAPI file](Importing-HAR-and-OpenAPI).
