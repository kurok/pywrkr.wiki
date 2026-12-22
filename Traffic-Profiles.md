# Traffic Profiles

A traffic profile changes the request rate during a run, so you can test waves, spikes or a daily pattern. It needs `--rate` and `-d`, and cannot be used with `--rate-ramp`.

```bash
pywrkr http://localhost:8080/ --rate 500 -c 100 -d 120 --traffic-profile sine
```

Set `-c` high enough for the peak rate. See [Rate Limiting](Rate-Limiting).

## Pick a profile

| Profile | What it does | Good for |
|---------|--------------|----------|
| `sine` | Smooth wave | Autoscaling |
| `step` | Fixed levels, one after another | Testing load tiers |
| `sawtooth` | Climb, drop, repeat | Repeated warm-up |
| `square` | High, low, high, low | Sudden load changes |
| `spike` | Low rate with short bursts | Flash sales |
| `business-hours` | A day in one run | Daily patterns |
| `csv:FILE` | Your own curve | Replaying real traffic |

Change settings with `name:key=value,key=value`. Quote the whole value.

## Examples

```bash
# 4 waves, never below 30% of 1000 requests per second
pywrkr http://localhost:8080/ --rate 1000 -c 200 -d 120 --traffic-profile "sine:cycles=4,min=0.3"

# 100, then 500, then 1000 requests per second, 30 seconds each
pywrkr http://localhost:8080/ --rate 1000 -c 200 -d 90 --traffic-profile "step:levels=100,500,1000"

# 6 climbs from 30% to 100%
pywrkr http://localhost:8080/ --rate 500 -c 100 -d 120 --traffic-profile "sawtooth:cycles=6,min=0.3"

# 5 high/low pairs, low phase at 10%
pywrkr http://localhost:8080/ --rate 1000 -c 200 -d 120 --traffic-profile "square:cycles=5,low=0.1"

# Every 15 seconds, a 3 second burst
pywrkr http://localhost:8080/ --rate 200 -c 200 -d 120 --traffic-profile "spike:interval=15,spike_dur=3,multiplier=10,baseline=0.05"

# A 24-hour day in 5 minutes
pywrkr http://localhost:8080/ --rate 2000 -c 400 -d 300 --traffic-profile business-hours
```

Two things surprise people:

- In `step`, the levels are real requests per second. `--rate` is required but not used to scale them.
- In `spike`, the burst is `--rate x multiplier` and the time between bursts is `--rate x baseline`. With `--rate 200` and the defaults, that is 1000 in a burst and 40 between bursts.

All parameters and their defaults are in the [reference](https://github.com/kurok/pywrkr/blob/main/docs/load-modes.md#traffic-profiles).

## Replay a CSV file

Two columns: seconds from the start, and a rate.

```csv
time_sec,rate
0,100
30,500
60,1000
90,500
120,100
```

```bash
pywrkr http://localhost:8080/ --rate 1000 -c 200 -d 120 --traffic-profile "csv:traffic.csv"
```

pywrkr draws straight lines between the points. If you name the second column `multiplier` (or `factor`), the values scale `--rate` instead: `0.5` with `--rate 1000` means 500.

### Make a CSV from an nginx access log

This counts requests per second. It assumes one day of logs:

```bash
awk '{print $4}' access.log | cut -d: -f2-4 | sort | uniq -c | awk 'BEGIN{print "time_sec,rate"} {split($2,a,":"); s=a[1]*3600+a[2]*60+a[3]; if (first=="") first=s; print s-first "," $1}' > traffic.csv
```

Seconds with no requests are left out, so pywrkr draws a line across the gap.

## What you see

```text
  Target RPS:        200.00
  Actual RPS:        110.00
  Traffic Profile:   sine (cycles=2.0, min=10%)
  Rate Limit Waits:  439
```

**Target RPS** shows your `--rate`. A shaped run sends less on average, so a lower **Actual RPS** is normal. pywrkr warns only when it misses the average the curve asks for.

The throughput timeline at the end of the report shows the shape second by second.
