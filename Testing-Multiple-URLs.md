# Testing Multiple URLs

Sometimes you want to test several endpoints at once — like your homepage, API, and login page together. pywrkr can do this with a simple text file.

## Step 1: Create a URL file

Create a text file with one URL per line:

```bash
# urls.txt
http://localhost:8080/
http://localhost:8080/api/users
http://localhost:8080/api/products
http://localhost:8080/health
```

Lines starting with `#` are comments and will be skipped. Put a method in front of the URL to use something other than GET: `POST http://localhost:8080/api/orders`. Write a space in a URL as `%20`.

## Step 2: Run the test

```bash
pywrkr --url-file urls.txt -c 50 -d 30
```

This will test each URL separately with the same settings (50 connections, 30 seconds each), then show you a summary comparing all of them.

## What you get

After testing all URLs, pywrkr shows a comparison table:

```
    #  Method  URL                                Reqs       RPS       p50       p95       p99   Errs
  ───  ─────── ─────────────────────────────── ─────── ───────── ───────── ───────── ───────── ──────
    1  GET     http://localhost:8080/           15,612     520.4   15.00ms   45.00ms   98.00ms   0.0%
    2  GET     http://localhost:8080/api/users   9,306     310.2   25.00ms   80.00ms  150.00ms   0.0%
    3  GET     http://localhost:8080/health     36,003   1,200.1    3.00ms    8.00ms   15.00ms   0.0%
```

This makes it easy to spot which endpoint is slowest or has the most errors.

## Save results to JSON

```bash
pywrkr --url-file urls.txt -c 50 -d 30 --json multi-results.json
```

The JSON file will contain results for every URL, so you can process them later or compare across test runs.

If every request to an endpoint fails, the run exits with code 1. With `--threshold`, each endpoint is checked on its own and the summary gets an `SLO` column.

## Compare with a baseline

Each endpoint is compared with its own earlier result, so a slow `/checkout` is named even when `/health` is fine:

```bash
# Save one file with every endpoint
pywrkr --url-file urls.txt -c 50 -d 30 --save-baseline baseline.json

# Later: fail if any endpoint got more than 10% slower
pywrkr --url-file urls.txt -c 50 -d 30 --baseline baseline.json --fail-on "p95 > +10%"
```

- Endpoints are matched by method and URL, so their order in the file does not matter.
- An endpoint that is new or gone shows as `NEW` or `REMOVED`, but does not fail the run. Add `--strict-config` to make it fail.
- URLs that differ only in query **values** count as the same endpoint, and pywrkr refuses them in one file when a baseline is used. Put them in separate files.
- A baseline from a single-URL run does not work here, and the other way round.
- The baseline must be one file, not a glob.

`pywrkr compare` works on single runs. To compare one endpoint by hand, extract it first (the index starts at 0):

```bash
jq '.endpoints[0]' multi-results.json > first.json
```

## Tips

- **Start simple**: test 2-3 URLs first, then add more
- **Same settings for fair comparison**: all URLs get the same connections and duration
- **Watch for dependencies**: if `/api/users` is slow, it might slow down other tests running after it (they run one at a time, not in parallel)
- **Use comments** in your URL file to organize groups:

```bash
# Homepage
http://localhost:8080/

# API endpoints
http://localhost:8080/api/users
http://localhost:8080/api/products
http://localhost:8080/api/orders

# Health checks
http://localhost:8080/health
http://localhost:8080/ready
```
