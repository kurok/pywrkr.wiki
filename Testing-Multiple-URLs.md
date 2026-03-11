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

Lines starting with `#` are comments and will be skipped.

## Step 2: Run the test

```bash
pywrkr --url-file urls.txt -c 50 -d 30
```

This will test each URL separately with the same settings (50 connections, 30 seconds each), then show you a summary comparing all of them.

## What you get

After testing all URLs, pywrkr shows a comparison table:

```
============================================================
  MULTI-URL SUMMARY
============================================================
  URL                              RPS     p50      p95      p99    Errors
  /                              520.4   15ms     45ms     98ms    0.0%
  /api/users                     310.2   25ms     80ms    150ms    0.0%
  /api/products                  290.5   30ms     95ms    200ms    0.2%
  /health                       1200.1    3ms      8ms     15ms    0.0%
============================================================
```

This makes it easy to spot which endpoint is slowest or has the most errors.

## Save results to JSON

```bash
pywrkr --url-file urls.txt -c 50 -d 30 --json multi-results.json
```

The JSON file will contain results for every URL, so you can process them later or compare across test runs.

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
