# Simulating Real Users

A real user loads a page, reads it, and then clicks again. Use `-u` to run virtual users that pause between requests.

## Start here

```bash
pywrkr http://localhost:8080/ -u 100 -c 100 -d 60
```

This runs 100 users for 60 seconds. Each user sends a request, waits for the answer, pauses about 1 second, and repeats. `-u` needs `-d`.

## Always set -c

pywrkr sends all users through `-c` connections, and the default is only 10. With `-u 500` and no `-c`, users can end up waiting for a free connection inside pywrkr. That wait is counted as latency, so your server looks slower than it is.

Set `-c` to the same number as `-u`.

pywrkr warns you about this when the think time is 0 or you use a scenario. It does not warn when a slow server fills the connections.

## Change the think time

```bash
# Slow readers: about 2 seconds between requests
pywrkr http://localhost:8080/ -u 100 -c 100 -d 60 --think-time 2.0

# No pause at all
pywrkr http://localhost:8080/ -u 100 -c 100 -d 60 --think-time 0
```

The pause is random around the value you give. With the default jitter of 0.5, a think time of 1 second means 0.5 to 1.5 seconds. `--think-jitter 0` makes every pause the same.

## Start users gradually

```bash
pywrkr http://localhost:8080/ -u 500 -c 500 -d 120 --ramp-up 30
```

pywrkr starts the users evenly over 30 seconds, then all 500 run until second 120. The ramp-up is part of the 120 seconds and must be shorter than `-d`.

## Cookies and journeys

Each user keeps its own cookies, so a session cookie from your site stays with that user. Cookies from `-C` are sent too. Add `--no-session-cookies` to ignore cookies from the server.

For a journey with several steps (log in, browse, check out) and its own test data, use a [scenario](Scenarios-and-Test-Data).

## Read the result

```text
  Mode:              20 virtual users, 4.0s
  Duration:          4.00s
  Virtual Users:     20
  Ramp-up:           1.00s
  Think Time:        500.00ms (+/-50%)
  Avg Reqs/User:     7.7
```

**Avg Reqs/User** is the number of requests each user made. **Requests/sec** depends on the number of users, the think time and the response time.

## Which mode should I use?

| Question | Command |
|----------|---------|
| How many requests per second can it handle? | `pywrkr http://localhost:8080/ -c 100 -d 30` |
| Can it serve 500 users at once? | `pywrkr http://localhost:8080/ -u 500 -c 500 -d 60` |
| What happens when 1000 users arrive quickly? | `pywrkr http://localhost:8080/ -u 1000 -c 1000 -d 120 --ramp-up 10` |
| Does it hold 200 requests per second? | `pywrkr http://localhost:8080/ --rate 200 -c 50 -d 60` |

Full details: [load modes: virtual users](https://github.com/kurok/pywrkr/blob/main/docs/load-modes.md#virtual-users).
