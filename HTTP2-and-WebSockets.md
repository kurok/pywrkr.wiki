# HTTP/2 and WebSockets

## HTTP/2

Most CDNs, load balancers and proxies speak HTTP/2, and they behave differently under it: many requests share one connection. To test them the way browsers hit them:

```bash
pip install "pywrkr[http2]"
pywrkr --http2 -c 100 -d 30 https://edge.example.com/
```

Things to know:

- **`-c` means concurrent streams, not connections.** `-c 100` keeps 100 requests in flight over far fewer sockets. Keep that in mind when comparing with an HTTP/1.1 run.
- **The protocol is reported, not assumed.** Over `https://` the server picks via ALPN; if it only offers HTTP/1.1 you'll see that in the "NEGOTIATED PROTOCOL" block (and `http_versions` in JSON). Over `http://` pywrkr speaks HTTP/2 directly (h2c); a server that can't will fail the requests.
- **`--latency-breakdown` shows less.** DNS, TCP and TLS phases aren't available on this backend, so they're left out rather than shown as zero.
- Everything else — users, rate limits, profiles, scenarios, thresholds, baselines, distributed mode — works the same. Every distributed worker needs the extra installed.

## WebSockets

Give pywrkr a `ws://` or `wss://` URL and it switches to WebSocket mode. `-c` is the number of open sockets, `-d` how long to keep them, `--ramp-up` spreads out the handshakes.

```bash
# 500 sockets, one message per second each, measuring round-trip time
pywrkr wss://ws.example.com/feed -c 500 -d 60 \
       --ws-message '{"op":"ping"}' --ws-message-interval 1 --ws-expect-reply

# Connection storm: open 1000 sockets over 30 s and hold them for 5 minutes
pywrkr wss://ws.example.com/feed -c 1000 -d 300 --ramp-up 30
```

**Which latency is reported?**

- With `--ws-expect-reply`: the **message round-trip time**. Thresholds like `p95 < 100ms` apply to it.
- Without it: the **handshake** time.

Both are always shown separately as well. `--json` gets a `websocket` block with connections opened/failed/dropped, messages sent/received, reply timeouts and close codes.

Main options (full list in [All CLI Options](All-CLI-Options#websocket-options)):

| Option | Default | Does |
|--------|---------|------|
| `--ws-message TEXT` | — | Message to send; repeat to cycle several. None = connect and listen |
| `--ws-message-interval S` | 1.0 | Seconds between messages per socket |
| `--ws-expect-reply` | off | Time the reply to each message |
| `--ws-subprotocol NAME` | — | Subprotocol to offer |
| `--ws-ping-interval S` | off | Keep idle sockets alive |
| `--ws-reconnect` | off | Reopen sockets the server closes |

`wss://` uses the same TLS options as `https://` (`--ssl-verify`, `--ca-bundle`). Sockets are always closed cleanly, also on Ctrl-C (exit code 130). If no socket could be opened at all, the run exits 1.

### WebSocket steps in a scenario

A scenario can log in over HTTP and then open a socket with the same cookies and variables:

```json
{
  "steps": [
    {"name": "login", "path": "/api/login", "method": "POST",
     "extract": {"token": {"json": "$.token"}}},
    {"name": "subscribe", "ws": "wss://ws.example.com/feed?auth=${token}",
     "send": "{\"op\":\"subscribe\",\"channel\":\"orders\"}",
     "expect_message_contains": "\"subscribed\"",
     "hold": "30s"}
  ]
}
```

The step's latency covers handshake + send + waiting for the expected message; `hold` time isn't counted. Example: [`scenario-websocket.json`](https://github.com/kurok/pywrkr/blob/main/examples/scenario-websocket.json).

**Not supported yet:** a plain `ws://` target in distributed mode (mixed scenarios do work), Socket.IO/SockJS, gRPC and SSE.

More detail: README — [HTTP/2](https://github.com/kurok/pywrkr#http2) and [WebSocket Benchmarking](https://github.com/kurok/pywrkr#websocket-benchmarking).
