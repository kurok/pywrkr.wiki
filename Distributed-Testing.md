# Distributed Testing

Need more load than a single machine can generate? Run pywrkr on multiple machines — one master coordinates, workers do the actual testing.

## Why distributed?

A single machine can typically push 5,000-50,000 requests per second depending on hardware and the target server. If you need more, or want to test from different network locations, use distributed mode.

## How it works

```
  Machine A (master)  ──────►  Target Server  ◄──────  Machine B (worker)
        │                                                     ▲
        │                                                     │
        └──── coordinates ────────────────────────────────────┘

  Machine C (worker)  ──────►  Target Server
```

1. You start a **master** that waits for workers to connect
2. You start **workers** on other machines, pointing them at the master
3. The master sends the test configuration to all workers
4. All workers start testing simultaneously
5. Workers send results back to the master
6. The master combines everything and shows the total results

## Step 0: Pick a shared secret

Master and workers authenticate each other with a shared secret (HMAC-SHA256). It is **required** whenever the master binds to anything other than localhost — including the default `0.0.0.0` — and a worker refuses to connect to a non-loopback master without one.

```bash
# Same value on the master and on every worker
export PYWRKR_WORKER_SECRET="$(openssl rand -hex 32)"   # generate once, copy to every machine
```

Passing it through the environment keeps it out of the process list; `--worker-secret` works too.

The secret **authenticates**, it does not **encrypt**. The control channel is plain TCP, so the run's config (including `-A`, `-H`, cookies and body) crosses the network in clear text. Use a trusted network or a tunnel (SSH, WireGuard, a service mesh).

## Step 1: Start the master

On your main machine:

```bash
pywrkr http://target-server:8080/ --master --expect-workers 3 -c 100 -d 30
```

This means:
- Wait for **3 workers** to connect (for up to 300 s; change with `--worker-wait-timeout`)
- Each worker uses **100 connections** for **30 seconds** — `-c` is per node
- Total: 3 workers × 100 connections = 300 connections

`-n`, `--rate` and `--rate-ramp` are different: they describe the **cluster total**. `--expect-workers 3 -n 1000` sends 1,000 requests in total (334/333/333), and `--rate 300` means 300 req/s across the cluster, 100 per worker. The master logs the split when it sends the config.

## Step 2: Start workers

On each worker machine (with the same `PYWRKR_WORKER_SECRET`):

```bash
pywrkr --worker master-ip:9220
```

Replace `master-ip` with the IP address or hostname of your master machine.

## Step 3: Wait for results

Once all workers connect, the master tells them to start. When they finish, you get combined results on the master, including per-step stats for scenarios.

## Trying it on one machine

For a local test no secret is needed, as long as everything stays on loopback:

```bash
pywrkr http://localhost:8080/ --master --expect-workers 2 --bind 127.0.0.1 -c 20 -d 10
pywrkr --worker 127.0.0.1:9220    # in two other terminals
```

## When a worker goes missing

If fewer workers report than `--expect-workers` asked for, the run carried less load than you specified, so the master **exits 1**. Add `--allow-partial` to accept such a run. Either way the report carries `workers_reported` and `workers_expected` tags.

A worker exits `0` only when its results reached the master; any give-up (master unreachable or lost during the run, authentication refused, no config, missing HTTP/2 backend) exits `1`, and an interrupted run exits `130`. That makes workers safe to run under systemd, Kubernetes Jobs or CI agents.

If a connection or virtual user crashes on any worker, the master also exits `1`.

## Stopping a run early

- **Ctrl-C on the master** stops all workers. They send what they measured, and the master waits up to 10 seconds for them, prints the combined report marked `interrupted`, and exits `130`. A second Ctrl-C quits at once without a report.
- **Ctrl-C on one worker** stops only that worker. The others finish; the master then reports the run as `interrupted` and exits `130`.
- **If the master dies**, the workers notice the closed connection, stop their load and exit `1`.

## Change the master port

```bash
pywrkr http://target:8080/ --master --expect-workers 2 --port 5555 -c 50 -d 30
pywrkr --worker master-ip:5555
```

## Tips

- **Workers need network access to the target** — the master only coordinates, it doesn't proxy traffic
- **Use the same pywrkr version** on all machines. When upgrading, upgrade the workers first: an old worker does not understand the master's stop message
- **`--http2` runs need `pywrkr[http2]` on every worker**; a worker without it refuses the run
- **Live metrics:** `--export-interval` works in distributed mode too; the master sends the cluster-wide numbers and the workers send nothing (see [Monitoring Integration](Monitoring-Integration))
- **Firewalls**: open the master's port (default 9220) for incoming connections from workers
- A plain `ws://` target is not supported in distributed mode yet (a scenario that mixes HTTP and `ws:` steps does run distributed)

More detail: [README — Distributed Mode](https://github.com/kurok/pywrkr#distributed-mode).
