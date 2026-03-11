# Traffic Profiles

Real-world traffic doesn't arrive at a constant rate. It has spikes, waves, and patterns. The `--traffic-profile` option lets you shape your test traffic to match realistic patterns — sine waves, periodic spikes, business-hour curves, or replay actual production traffic from a CSV file.

This is useful for:
- Testing how your server handles traffic **spikes** and **bursts**
- Simulating **business-hour patterns** (quiet nights, busy afternoons)
- **Replaying real production traffic** curves from logs
- Verifying auto-scaling behavior under changing load

## How it works

`--traffic-profile` requires `--rate` (the base/peak rate) and `-d` (duration). The profile shapes the rate over time — sometimes high, sometimes low — based on the chosen pattern.

```bash
# Sine wave oscillating up to 500 req/s over 2 minutes
pywrkr http://localhost:8080/ --rate 500 -d 120 --traffic-profile sine
```

## Built-in profiles

### Sine wave

Smooth oscillation between a minimum and the base rate. Great for testing gradual load changes.

```bash
# Default: 2 cycles, minimum 10% of base rate
pywrkr http://localhost:8080/ --rate 1000 -d 120 --traffic-profile sine

# 4 cycles, minimum 30% of base rate
pywrkr http://localhost:8080/ --rate 1000 -d 120 --traffic-profile "sine:cycles=4,min=0.3"
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `cycles` | 2 | Number of full sine wave cycles over the test duration |
| `min` | 0.1 | Minimum rate as a fraction of `--rate` (0.1 = 10%) |

### Step

Jump between discrete RPS levels, spending equal time at each. Good for testing specific load tiers.

```bash
# Three load levels: 100, 500, then 1000 req/s
pywrkr http://localhost:8080/ --rate 1000 -d 90 --traffic-profile "step:levels=100,500,1000"

# Four levels including a cooldown
pywrkr http://localhost:8080/ --rate 1000 -d 120 --traffic-profile "step:levels=200,800,1000,200"
```

**Note:** Step profile uses **absolute RPS values** — the `--rate` is not used as a multiplier here.

| Parameter | Required | Description |
|-----------|----------|-------------|
| `levels` | Yes | Comma-separated RPS values for each step |

### Sawtooth

Linear ramp from minimum to peak, then reset. Repeats for each cycle. Good for testing how your server handles repeated ramp-ups.

```bash
# 3 ramp-up cycles, minimum 10% of base rate
pywrkr http://localhost:8080/ --rate 500 -d 120 --traffic-profile sawtooth

# Faster cycles with higher minimum
pywrkr http://localhost:8080/ --rate 500 -d 120 --traffic-profile "sawtooth:cycles=6,min=0.3"
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `cycles` | 3 | Number of sawtooth cycles |
| `min` | 0.1 | Minimum rate fraction |

### Square wave

Alternates between full rate and a low rate. Tests how your server handles sudden load changes.

```bash
# 3 on/off cycles, low phase at 20% of base rate
pywrkr http://localhost:8080/ --rate 1000 -d 60 --traffic-profile square

# 5 cycles, low phase at 10%
pywrkr http://localhost:8080/ --rate 1000 -d 120 --traffic-profile "square:cycles=5,low=0.1"
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `cycles` | 3 | Number of high/low cycles |
| `low` | 0.2 | Low-phase rate as a fraction of `--rate` |

### Spike

Baseline rate with periodic sharp bursts. Tests how your server handles sudden traffic spikes (flash sales, viral posts, etc.).

```bash
# Default: spike every 10s lasting 2s at 5x baseline
pywrkr http://localhost:8080/ --rate 200 -d 60 --traffic-profile spike

# Custom: spike every 15s, lasting 3s, at 10x, with 5% baseline
pywrkr http://localhost:8080/ --rate 200 -d 120 \
    --traffic-profile "spike:interval=15,spike_dur=3,multiplier=10,baseline=0.05"
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `interval` | 10 | Seconds between spike starts |
| `spike_dur` | 2 | Duration of each spike in seconds |
| `multiplier` | 5 | Spike rate = `--rate` × multiplier |
| `baseline` | 0.2 | Between-spike rate as a fraction of `--rate` |

### Business hours

Simulates a 24-hour business day compressed into your test duration. Low traffic at "night" (start and end), ramp up in the "morning", peak during "business hours", and ramp down in the "evening".

```bash
# 24-hour pattern compressed into 5 minutes
pywrkr http://localhost:8080/ --rate 2000 -d 300 --traffic-profile business-hours
```

No parameters — the curve is fixed:
- Hours 0–6: ~5% of base rate (night)
- Hours 6–9: ramp up to 100% (morning)
- Hours 9–17: ~85–100% with slight midday dip (business hours)
- Hours 17–21: ramp down to 5% (evening)
- Hours 21–24: ~5% (night)

## CSV replay

Replay a real traffic curve from a CSV file. Record your production traffic pattern, export it as CSV, and replay it in your load test.

```bash
pywrkr http://localhost:8080/ --rate 1000 -d 300 --traffic-profile "csv:traffic.csv"
```

### CSV format

The CSV needs at least two columns. A header row is auto-detected (if the first cell isn't a number, it's treated as a header).

**Absolute RPS** — the rate column contains the exact requests per second:

```csv
time_sec,rate
0,100
30,500
60,1000
90,500
120,100
```

**Multiplier mode** — the column is a factor applied to `--rate`. Use a header of `multiplier` or `factor`:

```csv
time_sec,multiplier
0,0.1
30,0.5
60,1.0
90,0.8
120,0.1
```

With `--rate 1000`, this would be: 100 → 500 → 1000 → 800 → 100 req/s.

### How interpolation works

- Between data points: **linear interpolation**
- Before the first point: holds the first value
- After the last point: holds the last value

So you only need to specify the "key frames" — pywrkr smoothly transitions between them.

### Creating a CSV from production logs

A quick way to generate a traffic CSV from your access logs:

```bash
# Count requests per second from an nginx log
awk '{print $4}' access.log | cut -d: -f2-4 | sort | uniq -c | \
    awk 'BEGIN{print "time_sec,rate"; t=0} {print t","$1; t+=1}' > traffic.csv
```

## Combining with other options

Traffic profiles work with virtual users too:

```bash
# 100 users, sine wave rate shaping
pywrkr http://localhost:8080/ -u 100 --rate 500 -d 120 \
    --think-time 0 --traffic-profile sine
```

Save results for comparison:

```bash
# JSON output with traffic profile info
pywrkr http://localhost:8080/ --rate 1000 -d 60 \
    --traffic-profile "spike:interval=10" --json results.json
```

The JSON output includes the traffic profile description in the `traffic_profile` field.

## What the results tell you

Traffic profile runs include extra info in the output:

```
  Target RPS:        1,000.00
  Traffic Profile:   sine (cycles=2.0, min=10%)
  Rate Limit Waits:  28,450
```

## Quick reference

| Profile | Pattern | Best for |
|---------|---------|----------|
| `sine` | Smooth wave | Gradual load changes, auto-scaling tests |
| `step` | Discrete jumps | Testing specific load tiers |
| `sawtooth` | Repeated ramps | Repeated warm-up behavior |
| `square` | On/off toggle | Sudden load change recovery |
| `spike` | Periodic bursts | Flash sale / viral event simulation |
| `business-hours` | Day/night curve | Realistic daily traffic patterns |
| `csv:file` | Custom curve | Replaying real production traffic |

## Rules

- `--traffic-profile` requires `--rate` and `-d`
- Cannot be combined with `--rate-ramp` (they're alternative ways to shape the rate)
- The `--rate` value is used as the base/peak rate for all built-in profiles (except `step`, which uses absolute levels)
