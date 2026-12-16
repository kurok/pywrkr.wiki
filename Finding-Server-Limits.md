# Finding Server Limits (Autofind)

Want to know the maximum number of users your server can handle? The `--autofind` flag does this automatically. No guessing needed.

## How it works

1. pywrkr starts with a small number of users (10 by default)
2. Runs a short test and checks: are errors low? Is latency OK?
3. If yes, doubles the users and tests again
4. Keeps going until the server starts struggling
5. Uses binary search to find the exact limit
6. Shows you a nice summary

## Basic usage

```bash
pywrkr http://localhost:8080/ --autofind
```

That's it. pywrkr will figure out everything on its own.

## Example output

```
============================================================
  AUTOFIND RESULTS
============================================================
  Maximum sustainable load: 280 users

  Step Results:
  Users |      RPS |     p50 |     p95 |     p99 | Errors | Status
     10 |      9.8 |   120ms |   180ms |   200ms |   0.0% | OK
     20 |     19.5 |   125ms |   190ms |   220ms |   0.0% | OK
     40 |     38.2 |   130ms |   250ms |   300ms |   0.0% | OK
     80 |     75.1 |   180ms |   400ms |   600ms |   0.0% | OK
    160 |    140.2 |   350ms |    1.2s |    2.1s |   0.0% | OK
    320 |    135.5 |    2.1s |    8.5s |   15.2s |   5.2% | FAIL
    240 |    138.1 |   800ms |    3.2s |    5.1s |   0.8% | OK
    280 |    136.8 |    1.1s |    4.8s |    7.2s |   0.9% | OK
    300 |    135.2 |    1.5s |    5.5s |    9.1s |   1.2% | FAIL
============================================================
```

Reading this: your server handles 280 users fine, but at 300+ it starts failing. Notice how RPS stops increasing after 160 users — the server is saturated.

## What counts as "failing"?

By default, pywrkr considers a step failed if:
- Error rate goes above **1%**, OR
- p95 latency goes above **5 seconds**

You can change these:

```bash
# Stricter: fail if errors > 0.5% or p95 > 2 seconds
pywrkr http://localhost:8080/ --autofind \
    --max-error-rate 0.5 \
    --max-p95 2.0
```

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | A sustainable load was found |
| 1 | Every request failed in every step: the target is probably down or the URL is wrong |
| 2 | The target answered, but no step passed. Try a smaller `--start-users` or looser limits |
| 130 | You stopped it with Ctrl-C. The result is reported as inconclusive |

## Customize the search

```bash
# Start from 50 users (if you know your server handles at least that many)
pywrkr http://localhost:8080/ --autofind --start-users 50

# Set a maximum to try (don't go above 5000 users)
pywrkr http://localhost:8080/ --autofind --max-users 5000

# Longer steps for more accurate results (60 seconds each instead of 30)
pywrkr http://localhost:8080/ --autofind --step-duration 60

# Grow slower: multiply by 1.5x instead of 2x each step
pywrkr http://localhost:8080/ --autofind --step-multiplier 1.5
```

## Save results

```bash
# Save detailed results to JSON for later analysis
pywrkr http://localhost:8080/ --autofind --json capacity-test.json
```

## Full example with all options

```bash
pywrkr http://localhost:8080/api \
    --autofind \
    --start-users 20 \
    --max-users 2000 \
    --step-duration 45 \
    --step-multiplier 1.5 \
    --max-error-rate 0.5 \
    --max-p95 3.0 \
    --json autofind-results.json
```

## Tips

- **Run autofind on a quiet server** — other traffic can affect results
- **Use longer step durations** (45-60s) for more reliable results
- **Run it a few times** — results can vary, so take the average
- **Use cache-busting** (`-R`) if your server has caches, to test the actual server, not the cache
