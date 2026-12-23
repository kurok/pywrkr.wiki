# Testing Multiple URLs

Put your endpoints in a file and pywrkr tests them one after another, then compares them.

## Step 1: Create the file

Save this as `urls.txt`, one URL per line:

```text
# Pages
http://localhost:8080/
http://localhost:8080/api/users
POST http://localhost:8080/api/orders
```

- A line that starts with `#` is a comment.
- Put a method before the URL to use something other than GET.
- Write a space in a URL as `%20`. Do not put anything after the URL, not even a comment.

## Step 2: Run it

```bash
pywrkr --url-file urls.txt -c 50 -d 30
```

Each URL gets the full run: 50 connections for 30 seconds. Three URLs take about 90 seconds. Options such as `-H` or `-b` apply to every URL.

## Step 3: Compare

```text
    #  Method  URL                                         Reqs       RPS       p50       p95       p99   Errs
  ───  ─────── ──────────────────────────────────────── ─────── ───────── ───────── ───────── ───────── ──────
    1  GET     http://127.0.0.1:18431/                    1,740     869.2    5.81ms    5.94ms    6.04ms   0.0%
    2  GET     http://127.0.0.1:18431/api/users           1,729     862.0    5.82ms    5.96ms    6.09ms   0.0%
    3  POST    http://127.0.0.1:18431/api/orders          1,720     857.7    5.85ms    5.96ms    6.21ms   0.0%
```

## Save the results

```bash
pywrkr --url-file urls.txt -c 50 -d 30 --json results.json
```

The JSON file holds every URL. With `--html-report report.html` or `-e report.csv` you get one file per URL: `report-1.html`, `report-2.html` and so on.

## Set limits

```bash
pywrkr --url-file urls.txt -c 50 -d 30 --threshold "p95 < 500ms"
```

Each URL is checked on its own. The table gets an `SLO` column, and one failing URL gives exit code 2.

## Compare with a baseline

Save one run, then compare later runs with it. Each URL is compared with its own earlier result.

```bash
pywrkr --url-file urls.txt -c 50 -d 30 --save-baseline baseline.json
pywrkr --url-file urls.txt -c 50 -d 30 --baseline baseline.json --fail-on "p95 > +10%"
```

The baseline is not saved when the run was interrupted, when a URL failed, or when an output file such as `--json` could not be written.

The rules for matching URLs are in [baselines with --url-file](https://github.com/kurok/pywrkr/blob/main/docs/ci.md#baselines-with---url-file).

## Tips

- Start with two or three URLs.
- URLs run one at a time, in file order. A heavy one can leave the server slow for the next.

Full details: [load modes: multi-URL](https://github.com/kurok/pywrkr/blob/main/docs/load-modes.md#multi-url-mode).
