# Rate Limiting

By default pywrkr sends requests as fast as it can. With `--rate` you choose how many requests per second to send. This page shows how to do that and how to read the result.

## Send at a fixed rate

```bash
pywrkr http://localhost:8080/ --rate 200 -c 20 -d 30
```

This aims for 200 requests per second for 30 seconds. All connections share the limit.

## Give pywrkr enough connections

`--rate` is an upper limit. A connection that waits for a response cannot send the next request. If each response takes 1 second, 10 connections (the default) send about 10 requests per second, whatever `--rate` says.

A simple rule: set `-c` above `rate x response time in seconds`. For 500 requests per second and 200 ms responses, that is more than 100.

## Check an SLA

"The API must answer within 100 ms at 500 requests per second":

```bash
pywrkr http://localhost:8080/api --rate 500 -c 100 -d 60 --threshold "p95 < 100ms" --fail-on-rate 95
```

- `--threshold` fails the run (exit code 2) when p95 is too high.
- `--fail-on-rate 95` fails the run (exit code 1) when less than 95% of the target rate was achieved. Without it, a run that sent too little can look like a pass.

## Increase the rate slowly

```bash
pywrkr http://localhost:8080/ --rate 100 --rate-ramp 1000 -c 200 -d 60
```

The rate grows in a straight line: 100 at the start, 550 after 30 seconds, 1000 at the end. Watch for the point where latency jumps or errors appear.

## Stop after a number of requests

```bash
pywrkr http://localhost:8080/ --rate 50 -n 500
```

This takes about 10 seconds.

## Read the result

Here the server can only handle about 100 requests per second, but we asked for 300:

```text
  Target RPS:        300.00
  Actual RPS:        102.00
  Rate Window:       3.000s of 3.193s (in-flight drain excluded)
  ...
  WARNING: achieved 102.00 rps of the 300.00 target (66% of the requested load was not sent). Raise --connections (or lower --rate) if the target matters.
```

- **Actual RPS** is what pywrkr achieved while it was sending. Compare it with **Target RPS**.
- A warning means the run missed the target by more than 10% (or by more than `--fail-on-rate` allows).
- The cause is either a slow server or too few connections. Raise `-c` first. If Actual RPS does not move, the server is the limit.
- **Rate Limit Waits** counts how often pywrkr paused to hold the rate.

## More shapes

For waves, spikes, daily curves or replayed traffic, see [Traffic Profiles](Traffic-Profiles).

Full details: [load modes: rate limiting](https://github.com/kurok/pywrkr/blob/main/docs/load-modes.md#rate-limiting).
