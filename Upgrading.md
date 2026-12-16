# Upgrading

What to check when you move to a new major version. The full list is in the [changelog](https://github.com/kurok/pywrkr/blob/main/CHANGELOG.md).

```bash
pip install --upgrade pywrkr
```

## From 3.0 to 4.0

**Exit codes in scripts**

| Situation | 3.0 | 4.0 |
|-----------|-----|-----|
| Wrong flag or value | 2 | **64** |
| Missing or invalid file for `compare`, `summary`, `har-import`, `openapi-import` | 1 | **64** |
| Invalid `--baseline` file, or a missing folder for `--json` and other outputs | 1 | **64** |
| URL without a host, or with a bad port | 1 | **64** |
| `--fail-on` rule on a metric that does not exist | 0 (shown as passed) | **3** (`[UNKNOWN]`) |
| Distributed run stopped early on a worker | 0 | **130** |
| A connection or user crashed on a distributed worker | 0 | **1** |

A `--baseline` file that does not exist still gives 1, after the run.

So 2 now means only "too slow". If your CI checks for `2`, also handle `64`. If it only checks "not 0", it keeps working, but it may fail where a broken rule used to pass.

**Baselines**

- `--baseline`, `--save-baseline` and `--json` must be three different files. See [how to keep a baseline up to date](Regression-Testing#keep-the-baseline-up-to-date).
- `--save-baseline` no longer saves a run that was interrupted or failed.
- `--url-file` now has [a baseline per endpoint](Testing-Multiple-URLs#compare-with-a-baseline). Save a new baseline: old ones do not match URLs with a query string.
- `compare` refuses a `--url-file` result. Extract one endpoint with `jq` first.
- Baselines saved by pywrkr 1.6.0 from a URL with `user:password@` contain that password. Save new ones, and change the password if you shared the file.

**Names and numbers**

- Reports keep query parameter names and hide only the values (`/search?q=<redacted>`). Scenario steps without a `name` get a new default name if their path has a query, so update any `step:` rule that uses one.
- The error rate of a scenario step used to be too low, because each failed request was counted twice. A `step:` threshold on `error_rate` may now fail where it used to pass.

**Distributed mode:** upgrade the workers first, then the master. Ctrl-C on the master now stops the workers.

## From 2.0 to 3.0

- **Python 3.11 or newer** is required.
- A run in which **every request fails** exits 1, also without a threshold. It used to exit 0.
- **Ctrl-C and SIGTERM** exit 130. They used to exit 0.
- A failed **metrics export** exits 4.
- `--otel-endpoint` and `--live` refuse to start when their extra is not installed. They used to run the benchmark first.
- These are refused instead of guessed: `-A` without a `:`, `-v` outside 0-4, spaces in a URL, and text after the URL in a `--url-file` line.
- In distributed mode only the master exports metrics. Upgrade the master and the workers together.
- In Python, `pywrkr.worker`, `pywrkr.make_url` and similar names are gone. Import them from `pywrkr.workers`, or `create_trace_config` from `pywrkr.backends`. `pywrkr.run`, `pywrkr.arun`, `Config` and `Result` did not change.

## GitHub Action

The Action version and the pywrkr version are separate. `uses: kurok/pywrkr@v4.0.0` picks the Action, and its `version` input picks the pywrkr release to install (default: `latest`). If you still use `kurok/pywrkr@v2`, it installs the latest pywrkr but does not know the new exit codes, so update both.
