# Your First Test

Let's run your very first benchmark. It takes about 30 seconds.

## Step 1: Pick a URL to test

You need a running web server to test against. For example:
- Your local development server: `http://localhost:8080`
- A staging environment: `http://staging.example.com`

> **Important:** Only test servers you own or have permission to test. Don't benchmark other people's websites!

## Step 2: Run the test

```bash
pywrkr http://localhost:8080/
```

That's it! This will:
- Open **10 connections** to your server (the default)
- Send requests as fast as possible for **10 seconds** (the default)
- Show you the results

## Step 3: Read the results

You'll see something like this:

```
======================================================================
  BENCHMARK RESULTS
======================================================================
  Mode:              10 connections, 10.0s
  Duration:          10.05s
  Keep-Alive:        yes
  Total Requests:    5,230
  Total Errors:      0
  Requests/sec:      520.40
  Transfer/sec:      1.23MB/s
  Total Transfer:    12.35MB

======================================================================
  LATENCY STATISTICS
======================================================================
    Min:            1.20ms
    Max:          150.00ms
    Mean:          19.00ms
    Median:        15.00ms
    Stdev:         12.00ms

  Latency Percentiles:
    p50            15.00ms
    p75            22.00ms
    p90            35.00ms
    p95            45.00ms
    p99            98.00ms
```

### What does this mean?

| Line | What it tells you |
|------|-------------------|
| **Total Requests: 5,230** | Your server handled 5,230 requests in 10 seconds |
| **Total Errors: 0** | No requests failed — that's great! |
| **Requests/sec: 520.40** | Your server handled ~520 requests every second |
| **Mean: 19.00ms** | On average, each request took 19 milliseconds |
| **p95: 45.00ms** | 95% of requests were faster than 45ms |
| **p99: 98.00ms** | 99% of requests were faster than 98ms |

### What are percentiles?

Imagine you sorted all your requests from fastest to slowest:
- **p50 (median)** — the request in the middle. Half were faster, half were slower.
- **p95** — only 5% of requests were slower than this. This is what most of your users experience.
- **p99** — only 1% of requests were slower. This catches the "worst case" outliers.

**p95 is usually the most important number.** It tells you what the experience is like for almost all your users.

## Next steps

Now that you've run your first test, check out [Basic Examples](Basic-Examples) for more things you can do!
