# Rate Limiting

Sometimes you don't want to blast your server as fast as possible. Instead, you want to send requests at a **specific, controlled rate** — like exactly 500 requests per second.

This is useful for:
- Testing if your server meets SLA requirements at a given load
- Measuring latency under a specific traffic level
- Finding the exact breaking point by slowly increasing the rate

## Send requests at a fixed rate

```bash
# Send exactly 200 requests per second for 30 seconds
pywrkr http://localhost:8080/ --rate 200 -d 30
```

Without `--rate`, pywrkr sends requests as fast as the server can handle. With `--rate 200`, it sends one request every 5 milliseconds (1000ms / 200), no matter how fast the server responds.

## Why is this useful?

Imagine your SLA says "the API must respond within 100ms at 500 requests per second."

Without rate limiting, pywrkr might send 2,000 req/s and show high latency — but you don't care about 2,000 req/s. You only need to know: **at exactly 500 req/s, is latency under 100ms?**

```bash
# Test your SLA: 500 req/s for 60 seconds
pywrkr http://localhost:8080/api --rate 500 -d 60
```

## Gradually increase the rate (rate ramp)

Want to find where your server starts struggling? Start low and increase:

```bash
# Start at 100 req/s, increase to 1000 req/s over 60 seconds
pywrkr http://localhost:8080/ --rate 100 --rate-ramp 1000 -d 60
```

This linearly increases the rate:
- At second 0: 100 req/s
- At second 30: 550 req/s
- At second 60: 1000 req/s

Watch the results — when latency suddenly jumps or errors appear, that's your server's breaking point.

## Combine rate with request count

```bash
# Send at 50 req/s, stop after exactly 500 requests
pywrkr http://localhost:8080/ --rate 50 -n 500
```

This takes about 10 seconds (500 requests / 50 per second).

## What the results tell you

Rate-limited results include extra info:

```
  Requests/sec:      498.20
  Target RPS:        500.00
  Rate Limit Waits:  14,900
```

- **Requests/sec** — what actually happened (should be close to the target)
- **Target RPS** — what you asked for
- **Rate Limit Waits** — how many times workers had to pause to stay at the target rate. High number = good (means your server is faster than the rate, so the limiter is holding back)

If **Requests/sec is much lower** than Target RPS, your server can't keep up at that rate.

## Traffic profiles — beyond linear ramps

Need more than a linear ramp? The `--traffic-profile` option lets you shape traffic as sine waves, periodic spikes, business-hour curves, or replay real traffic from a CSV file.

```bash
# Sine wave oscillating up to 500 req/s
pywrkr http://localhost:8080/ --rate 500 -d 120 --traffic-profile sine

# Periodic traffic spikes
pywrkr http://localhost:8080/ --rate 200 -d 60 --traffic-profile "spike:interval=10,multiplier=5"

# Replay production traffic from a CSV
pywrkr http://localhost:8080/ --rate 1000 -d 300 --traffic-profile "csv:traffic.csv"
```

See the full **[Traffic Profiles](Traffic-Profiles)** page for all shapes and options.

## Quick comparison

| Mode | Command | Use case |
|------|---------|----------|
| Max speed | `pywrkr url -c 100 -d 30` | "How fast can my server go?" |
| Fixed rate | `pywrkr url --rate 500 -d 30` | "How does my server perform at 500 req/s?" |
| Rate ramp | `pywrkr url --rate 100 --rate-ramp 1000 -d 60` | "At what rate does my server break?" |
| Traffic profile | `pywrkr url --rate 500 -d 120 --traffic-profile sine` | "How does my server handle realistic traffic patterns?" |
