# Upgrading

What to check when you move to a new major version. The full list is in the [changelog](https://github.com/kurok/pywrkr/blob/main/CHANGELOG.md).

```bash
pip install --upgrade pywrkr
```

## From 5.0 to 6.0

6.0 is a correctness release. Settings that pywrkr silently ignored now work, or stop the run with exit code 64.

- **Distributed runs:** upgrade the master and all workers together. Workers now run every `assert_*` check. If the scenario uses `assert_json`, `assert_header`, `assert_body_regex` or `assert_max_latency`, the result of an older worker is discarded.
- **Expected errors:** a 4xx or 5xx status that a step expects with `assert_status` is not an error any more. Such runs report fewer errors.
- **Pauses:** `think_time: 0` in a scenario means no pause. Before, `--think-time` (1 second) was used.
- **Scenario files:** a file is refused if it has a `think_time` that is not a number of 0 or more, `assert_*` checks on a `ws:` step, a data set that is not declared, or too few rows for `unique`. Without `-u`, `unique` needs one row for each connection (`-c`, 10 by default).
- **Options without effect:** remove them. `--autofind` refuses options such as `--scenario`, `--data` and `--ramp-up`. A `ws://` target refuses `--export-interval`, `--live`, `-t`, `--think-time` and others. An HTTP target refuses all `--ws-*` options.
- **WebSocket reconnects:** `--ws-reconnect-delay` applies before every reconnect, so a server that closes its sockets sees about one attempt per second and connection.
- **OpenAPI imports:** the path of the server URL (such as `/v1`) is now part of each step. If you added it by hand before, do not add it to a new import.
- **Baselines:** a comparison with a baseline from an older distributed run can report a config difference. Save a new baseline if you use `--strict-config`.
- **Python:** `run()` and `arun()` raise `ValueError` for a load option that is out of range. `Scenario().think_time` is `None` by default.

## From 4.x to 5.0

5.0 is a security release. Check the items below before you upgrade.

### Breaking changes

- **Credentials need certificate verification.** A run that sends `-A`, `-C`, a credential header (such as `Authorization` or `X-Api-Key`) or `user:pass@` in the URL to `https://` or `wss://` now exits 64 unless you add `--ssl-verify` (or `--ca-bundle`). For a lab server you can use `--allow-insecure-credentials`. In Python, `run()` and `arun()` raise `InsecureCredentialsError`.
- **Distributed runs with `--worker-secret`:** upgrade the master and all workers together. An old and a new node refuse each other.

```bash
pywrkr https://api.example.com/ -A @auth.txt --ssl-verify
```

### Redirects and hosts

- With `--follow-redirects`, your headers are no longer sent to another scheme, host or port (also `http` to `https`). Use the final URL.
- A WebSocket handshake that gets a redirect now fails. Give a `ws://` or `wss://` target its final URL. (5.0 refuses `--follow-redirects` for a `ws://` target; 6.0 accepts it. It works for `ws:` steps in a scenario.)
- The Prometheus push and the OpenTelemetry export do not follow redirects. A 3xx answer is a failed export (exit 4). Give the final URL.

### Scenarios and input

- A step `path` must start with `/`, `?` or `#`, also after `${...}` is filled in.
- A `ws:` URL that takes its host from a variable must point to the same host as the run's URL.
- A `-C` value that starts with `@` and has no `=` is now a file name.
- A cookie with a line break or NUL is refused.
- A bad `--otel-endpoint` or `--prom-remote-write` URL exits 64 before the run.
- `openapi-import` ignores a relative server URL such as `/v1`. Pass `--base-url`.
- `openapi-import` with `user:password@` in an `https` spec URL needs verification or `--allow-insecure-credentials`.
- `${randstr(n)}` is limited to 1048576 characters.

### TLS settings

- `--ca-bundle` and `PYWRKR_CA_BUNDLE` now turn verification on.
- `PYWRKR_CA_BUNDLE` together with `PYWRKR_SSL_VERIFY=0` exits 64.
- `run()` and `arun()` read `PYWRKR_SSL_VERIFY` and `PYWRKR_CA_BUNDLE` when you give no TLS settings.

### Reports

- The error breakdown groups unregistered status codes (for example 522) as `5xx (unregistered)`. The status code table still shows them.
- The invalid-JSON extract error no longer includes the parser's position text.
- Markdown in `--title` is shown as plain text.

### Deployment files

- The GitHub Action `url` input must start with `http://`, `https://`, `ws://` or `wss://`. Move other flags to `args`.
- The Action's PR comment edits only its own comment. With a GitHub App token set `comment-author`.
- The multi-region image uses Python 3.13 and runs as a non-root user. The stack needs Terraform 1.9 or later and refuses private targets by default.

### New and useful

Credentials can come from `PYWRKR_BASIC_AUTH`, `PYWRKR_COOKIE`, `PYWRKR_HEADERS`, or from `@FILE` with `-A`, `-C` and `-H`. See [Basic Examples](Basic-Examples#keep-secrets-off-the-command-line).

## From 4.0 to 4.1

- `--rate-ramp` and `--traffic-profile` runs now send the load you ask for. With many connections this can be far more requests than before.
- With `--url-file`, `--html-report r.html` and `-e r.csv` write `r-1.html`, `r-2.html` and so on.
- `har-import` names steps `Step N: METHOD /path`. Update `step:` rules and baselines that use old names.
- `summary` exits 2 for an autofind result that found no sustainable load.

## From 3.0 to 4.0

- A wrong command line exits **64** (it was 2). 2 now means only that a limit was broken.
- A `--fail-on` rule that cannot be checked exits 3.
- A worker whose run was cut short exits 130.
- `--baseline`, `--save-baseline` and `--json` must be three different files. Interrupted and failed runs are not saved.
- `--url-file` compares [one baseline per endpoint](Testing-Multiple-URLs#compare-with-a-baseline). Save a new one. `compare` refuses a `--url-file` result.
- Reports keep query parameter names and hide the values, so default names of scenario steps can change.
- Baselines saved by 1.6.0 from a URL with a password contain it. Save new ones and change the password if you shared the file.

## From 2.0 to 3.0

- Python 3.11 or newer is required.
- A run where every request fails exits 1. Ctrl-C and SIGTERM exit 130. A failed metrics export exits 4.
- `--otel-endpoint` and `--live` stop before the run if their extra is missing.
- `-A` without `:`, `-v` outside 0-4, spaces in a URL and extra text in a `--url-file` line are refused.
- In distributed mode only the master exports metrics.
- In Python, old names such as `pywrkr.worker` and `pywrkr.make_url` are gone. Import them from `pywrkr.workers`.

## GitHub Action

The Action version and the pywrkr version are separate. `uses: kurok/pywrkr@v6.0.0` picks the Action. Its `version` input picks the pywrkr release to install (default: `latest`). An older Action tag can still install the newest pywrkr, so update the tag and check both.
