# HTTP/2 and WebSockets

How to load test HTTP/2 servers and WebSocket servers. The full reference is [protocols.md](https://github.com/kurok/pywrkr/blob/main/docs/protocols.md).

## HTTP/2

Install the extra, then add `--http2`:

```bash
pip install "pywrkr[http2]"
pywrkr https://api.example.com/ --http2 -c 100 -d 30
```

Check which protocol you really got. The report has this block:

```text
  NEGOTIATED PROTOCOL
    HTTP/1.1:         20 (100.0%)

    WARNING: 20 request(s) did not use HTTP/2. The server offered HTTP/1.1;
             these numbers are not HTTP/2 numbers.
```

If you see the warning, the server does not offer HTTP/2 on that URL.

Things to know:

- `-c 100` means 100 requests in flight, over far fewer connections than with HTTP/1.1.
- With an `http://` URL pywrkr speaks HTTP/2 directly (h2c). If the server cannot, the requests fail.
- `--latency-breakdown` shows only TTFB, Transfer and Total.
- WebSocket steps in a scenario do not work with `--http2`.

## WebSockets

Use a `ws://` or `wss://` URL. `-c` is the number of open sockets, `-d` how long to keep them.

Send one message per second on each socket and time the replies:

```bash
pywrkr ws://localhost:8080/ws -c 5 -d 3 --ws-message ping --ws-message-interval 0.5 --ws-expect-reply
```

You should see something like:

```text
  Connections Opened:  5
  Connections Failed:  0
  Connections Dropped: 0
  Messages Sent:       30 (10.00/s)
  Messages Received:   30 (10.00/s)
  Round-trip latency: min 88.83us · mean 166.37us · p50 160.67us · p95 227.62us · p99 265.71us · max 265.71us
```

Open 1000 sockets over 30 seconds and just hold them:

```bash
pywrkr wss://ws.example.com/feed -c 1000 -d 300 --ramp-up 30
```

Which time is "the latency"?

- With `--ws-expect-reply`: the time from sending a message to its reply.
- Without it: the time to open the connection (handshake).

Useful options:

| Option | What it does |
|--------|--------------|
| `--ws-message TEXT` | Message to send. Repeat for several. Without it, only connect and listen. |
| `--ws-message-interval 1` | Seconds between messages on one socket. |
| `--ws-expect-reply` | Wait for a reply to each message. |
| `--ws-subprotocol NAME` | Offer a subprotocol. |
| `--ws-ping-interval 20` | Send pings on idle sockets. |
| `--ws-reconnect` | Reopen sockets that close, after a pause of `--ws-reconnect-delay` (1 second by default). |
| `--no-session-cookies` | Ignore cookies that the server sets. By default each socket keeps its own and sends them again when it reconnects. |
| `-H "Name: value"` | Header for the handshake. |

`-A` and `-H` are sent with the WebSocket handshake.

If something goes wrong:

| You see | Meaning |
|---------|---------|
| `ws_handshake_404` | The server answered 404. Check the path. |
| `ws_handshake_401` or `403` | Authentication is missing or wrong. |
| `ws_handshake_302` | The URL redirects. Use the final URL, or add `--follow-redirects`. |
| `ws_reply_timeout` | No reply in time. Raise `--ws-reply-timeout`. |
| `ws_closed_by_peer` | The server closed the socket. A `ws:` step in a scenario also fails with it when the server closes during `hold` or before the expected message. |

If no socket can be opened, pywrkr exits 1.

### Log in over HTTP, then open a socket

A scenario can do both, with the same cookies and variables. See [Scenarios and Test Data](Scenarios-and-Test-Data) and [`scenario-websocket.json`](https://github.com/kurok/pywrkr/blob/main/examples/scenario-websocket.json).
