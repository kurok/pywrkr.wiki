# Finding Server Limits (Autofind)

`--autofind` searches for the largest number of users your server can handle. It runs short tests with more and more users until one fails.

## Run it

```bash
pywrkr http://localhost:8080/ --autofind
```

With the defaults it starts at 10 users, doubles each step, and runs each step for 30 seconds. After the first failed step it narrows down between the last good and the first bad number.

## What counts as failing

A step fails when:

- more than **1%** of requests are errors, or
- the p95 latency is above **5 seconds**.

Change the limits to match what you need:

```bash
pywrkr http://localhost:8080/ --autofind --max-error-rate 0.5 --max-p95 2.0
```

## Read the result

```text
  Maximum sustainable load: 37 users

  Step Results:
  Users |      RPS |     p50 |     p95 |     p99 | Errors | Status
     20 |     39.0 |    22ms |   170ms |   212ms |   0.0% | OK
     40 |     76.7 |    29ms |   319ms |   401ms |   0.0% | FAIL
     30 |     60.0 |    22ms |   231ms |   314ms |   0.0% | OK
     35 |     67.7 |    23ms |   286ms |   369ms |   0.0% | OK
     37 |     72.0 |    28ms |   298ms |   381ms |   0.0% | OK
```

This run used `--max-p95 0.3`. 40 users broke the limit, so pywrkr tried 30, 35 and 37. The answer is 37 users.

A "user" here sends a request, pauses (1 second by default), and sends again. The number depends on `--think-time`.

## Tune the search

```bash
# Start higher, stop at 5000 users
pywrkr http://localhost:8080/ --autofind --start-users 50 --max-users 5000

# Longer steps give steadier results
pywrkr http://localhost:8080/ --autofind --step-duration 60

# Grow more slowly
pywrkr http://localhost:8080/ --autofind --step-multiplier 1.5

# Skip caches and save the result
pywrkr http://localhost:8080/ --autofind -R --json capacity.json
```

Keep `--step-duration` above 0.

## Limits of autofind

Autofind sends plain GET requests with no headers, body, authentication or cookies. pywrkr refuses those options, and also `-u`, `-d`, `-n`, `--rate` and `--threshold`. Do not combine it with `--scenario`: the scenario is ignored.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | At least one step passed |
| 1 | Every request failed in every step. The server is probably down or the URL is wrong |
| 2 | The server answered, but no step passed. Try a smaller `--start-users` or looser limits |
| 4 | A step passed, but the metrics export failed |
| 130 | You stopped it with Ctrl-C. The result is inconclusive |

## Tips

- Test a quiet server. Other traffic changes the result.
- Run it more than once and compare.
- Make sure the machine running pywrkr is not the limit. Check its CPU.

Full details: [load modes: autofind](https://github.com/kurok/pywrkr/blob/main/docs/load-modes.md#autofind).
