# Basic Examples

Copy, paste and change the URL. All options are on [All CLI Options](All-CLI-Options).

## Connections and duration

```bash
# 100 connections for 30 seconds
pywrkr http://localhost:8080/ -c 100 -d 30
```

The defaults are 10 connections and 10 seconds. Start small and increase until you see errors or high latency.

## An exact number of requests

```bash
pywrkr http://localhost:8080/ -n 1000 -c 50
```

Use `-n` or `-d`, not both.

## Send a POST request

```bash
pywrkr http://localhost:8080/api/data -m POST \
    -b '{"name": "test"}' \
    -H "Content-Type: application/json"
```

Read a large body from a file with `-p`:

```bash
echo '{"name": "test"}' > body.json
pywrkr http://localhost:8080/api/data -m POST -p body.json \
    -H "Content-Type: application/json"
```

## Headers, login and cookies

```bash
pywrkr http://localhost:8080/api -H "X-Request-Source: load-test"
pywrkr http://localhost:8080/api -A admin:test-password
pywrkr http://localhost:8080/ -C "session=abc123" -C "lang=en"
```

`-A` needs a `:`. For an empty password write `-A admin:`.

Each connection also keeps the cookies that the server sets. Add `--no-session-cookies` to ignore them.

### Keep secrets off the command line

Other users on the same machine can see command-line arguments. Put real passwords and tokens in a file or an environment variable.

```bash
umask 077
printf 'svc:%s\n' "$SERVICE_PASSWORD" > auth.txt
pywrkr https://api.example.com/ -A @auth.txt --ssl-verify

PYWRKR_HEADERS="Authorization: Bearer $API_TOKEN" \
    pywrkr https://api.example.com/ --ssl-verify
```

`-H @FILE` and `-C @FILE` work the same way. `PYWRKR_BASIC_AUTH` and `PYWRKR_COOKIE` also exist.

### Credentials over HTTPS need `--ssl-verify`

If you send a password, a cookie or a token to an `https://` URL without `--ssl-verify`, pywrkr stops with exit code 64 and sends nothing. Add `--ssl-verify`. If your server has a private CA, use `--ca-bundle ca.pem`. Only for a lab server that you trust, use `--allow-insecure-credentials`.

## Skip the cache

`-R` adds a unique `_cb=...` parameter to each URL, so a cache cannot answer for your server.

```bash
pywrkr http://localhost:8080/api -R -c 100 -d 30
```

## See where the time goes

```bash
pywrkr http://localhost:8080/ -d 5 --latency-breakdown
```

The report gets an extra section (from a small local test server):

```text
  LATENCY BREAKDOWN (averages)
======================================================================
    DNS Lookup:                 n/a
    TCP Connect:             1.42us  (min=0.00us, max=1.02ms, p50=0.00us, p95=0.00us)
    TLS Handshake:              n/a
    TTFB:                   11.11ms  (min=10.15ms, max=12.96ms, p50=11.21ms, p95=11.70ms)
    Transfer:                9.18us  (min=2.42us, max=198.33us, p50=8.88us, p95=18.58us)
    Total:                  11.12ms  (min=10.16ms, max=12.97ms, p50=11.22ms, p95=11.71ms)

    New Connections:    10
    Reused Connections: 4,470
```

TTFB is the time until the first byte of the answer. `TLS Handshake` shows `n/a` because the TLS time is part of `TCP Connect`.

## Save the results

```bash
pywrkr http://localhost:8080/ -d 30 --json results.json --html-report report.html
```

See [Output Formats](Output-Formats).

## Next steps

- [Simulating Real Users](Simulating-Real-Users)
- [Rate Limiting](Rate-Limiting)
- [Finding Server Limits](Finding-Server-Limits)
