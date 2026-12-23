# Distributed Testing

Use several machines when one cannot make enough load. One master hands out the work, the workers send the requests, and the master prints one combined report. The full reference is [distributed.md](https://github.com/kurok/pywrkr/blob/main/docs/distributed.md).

## Try it on one machine

Open three terminals. No secret is needed on `127.0.0.1`.

Terminal 1, the master:

```bash
pywrkr http://127.0.0.1:8080/ --master --expect-workers 2 --bind 127.0.0.1 -c 10 -n 1000
```

Terminals 2 and 3, one worker each:

```bash
pywrkr --worker 127.0.0.1:9220
```

The master stays quiet while it waits. The workers print nothing when all goes well. At the end the master shows the report:

```text
  Connections:       20
  Total Requests:    1,000
  Total Errors:      0
```

## Run it on several machines

**1. Make a secret.** Create it once and set the same value on every machine:

```bash
openssl rand -hex 32
export PYWRKR_WORKER_SECRET='<paste the value here>'
```

**2. Start the master** (first, always):

```bash
pywrkr http://target.example.com:8080/ --master --expect-workers 3 -c 100 -d 30
```

**3. Start a worker** on each of the other three machines:

```bash
pywrkr --worker master-host:9220
```

A worker gets all test settings from the master. Any other option than `--worker-secret` is refused.

Open port 9220 on the master for the workers. Each worker must reach the target itself.

The secret only proves who is who. It does not encrypt. Passwords and headers cross the network in clear text, so use a private network or a tunnel (SSH, WireGuard).

## How much load do you get?

| You set | With 3 workers |
|---------|----------------|
| `-n 1000` | 1000 requests in total |
| `--rate 300` | 300 requests per second in total |
| `-c 100` | 100 connections on **each** worker |
| `-u 100 -d 60` | 100 virtual users on **each** worker |
| `-d 30` | every worker runs 30 seconds |

A traffic profile with fixed numbers (`step` levels or a CSV of rates) also runs in full on each worker.

## When something goes wrong

| Problem | What happens and what to do |
|---------|-----------------------------|
| `a master on a non-loopback bind address requires --worker-secret` | Set the secret, or add `--bind 127.0.0.1` for a local test. |
| `cannot reach master` | Start the master first. Check the address and the firewall. |
| `auth failed ... (wrong secret)` | The secrets differ. |
| `timed out after 300s waiting for workers` | Not all workers connected. Raise `--worker-wait-timeout` or check them. |
| `only 2 of 3 workers returned results` | The master exits 1 because the load was lower than asked. Add `--allow-partial` to accept it. |
| `did not evaluate the scenario's assertions` | The worker runs an older version, so its result is discarded. Upgrade it. |
| `--http2` run refused | Install `pywrkr[http2]` on every worker. |

## Stop a run early

- **Ctrl-C on the master** stops all workers. You get a report marked `interrupted`. Exit code 130. A second Ctrl-C quits without a report.
- **Ctrl-C on one worker** stops only that worker. The master reports the run as `interrupted` when the others finish.
- **If the master dies**, the workers stop.

## Tips

- Install the same pywrkr version everywhere. With a secret, a 5.0 node and an older node refuse each other, so upgrade the master and all workers together.
- Use `--port 5555` on the master and `--worker master-host:5555` to change the port.
- A plain `ws://` target cannot run distributed. A scenario with `ws:` steps can.
- `--live` does not work with `--master`. For live metrics, use `--export-interval`; see [Monitoring Integration](Monitoring-Integration).
