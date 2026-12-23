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
  Maximum sustainable load: 70 users

  Step Results:
  Users |      RPS |       p50 |       p95 |       p99 | Errors | Status
     20 |    131.9 |   51.08ms |   76.56ms |  103.71ms |   0.0% | OK
     40 |    194.2 |  104.73ms |  154.21ms |  208.68ms |   0.0% | OK
     80 |    193.2 |  308.24ms |  349.58ms |  412.19ms |   0.0% | FAIL
     60 |    192.3 |  206.05ms |  250.57ms |  312.03ms |   0.0% | OK
     70 |    192.1 |  255.54ms |  299.83ms |  361.27ms |   0.0% | OK
     75 |    192.9 |  281.55ms |  317.79ms |  414.04ms |   0.0% | FAIL
```

This run used `--max-p95 0.3`. 80 users broke the limit, so pywrkr tried 60, 70 and 75. The answer is 70 users.

If no step fails, pywrkr did not find the limit. The result then says `Sustainable load: at least 10 users (no step failed up to --max-users 10)`. Raise `--max-users`.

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

## Limits of autofind

Autofind sends plain GET requests with no headers, body, authentication or cookies. pywrkr refuses those options, and also `-u`, `-d`, `-n`, `--rate`, `--threshold`, `--scenario`, the baseline options and the report files other than `--json`.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | At least one step passed |
| 1 | Every request failed or got no answer in every step. The server is probably down or the URL is wrong |
| 2 | The server answered, but no step passed. Try a smaller `--start-users` or looser limits |
| 4 | A step passed, but the metrics export failed |
| 130 | You stopped it with Ctrl-C. The result is inconclusive |

## Tips

- Test a quiet server. Other traffic changes the result.
- Run it more than once and compare.
- Make sure the machine running pywrkr is not the limit. Check its CPU.

Full details: [load modes: autofind](https://github.com/kurok/pywrkr/blob/main/docs/load-modes.md#autofind).
