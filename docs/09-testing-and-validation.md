# Testing and validation

## Addressing and network tests

| Test | Command / action | Expected result |
|---|---|---|
| Backend address | `ip -br addr` on backend | `192.168.93.10/24` |
| Proxy address | `ip -br addr` on proxy | `192.168.93.11/24` |
| Backend-to-proxy reachability | `ping -c 4 192.168.93.11` from backend | Replies |
| Proxy-to-backend reachability | `ping -c 4 192.168.93.10` from proxy | Replies |
| DNS | `getent ahostsv4 example.com` | IPv4 answers |

## Backend tests

```bash
curl -I http://127.0.0.1/
curl -I http://192.168.93.10/
curl -I http://127.0.0.1/about.html
curl -I http://127.0.0.1/missing.html
```

Expected statuses: homepage `200`, About page `200`, missing file `404`.

## Proxy tests

```bash
nginx -t
curl -I http://127.0.0.1/
curl -I http://127.0.0.1/about.html
```

The response body from the proxy homepage identifies the backend (`nginx-backend`, `192.168.93.10`). From Windows, browse to `http://192.168.93.11/` and `http://192.168.93.11/about.html`.

## Firewall boundary tests

- Proxy to backend TCP/80: succeeds.
- Windows host directly to backend TCP/80: blocked after the backend rich rule is applied.
- Windows host to proxy TCP/80: succeeds.

A successful ping to the backend does not contradict a blocked TCP/80 connection; ICMP and TCP are different traffic types.

## Log verification

Proxy access log:

```bash
tail -n 10 /var/log/nginx/reverse_proxy_access.log
```

Backend access log:

```bash
tail -n 10 /var/log/nginx/backend_access.log
```

The backend log demonstrated:

```text
192.168.93.11 ... client_ip="192.168.93.1" host="192.168.93.11"
```

`$remote_addr` is the proxy's TCP source address. `$http_x_forwarded_for` contains the original client IP forwarded by the proxy. Trust forwarded headers only from known proxies.

## Browser cache responses

The lab observed both `200 OK` and `304 Not Modified`. A `304` is a cache-validation response: the browser can reuse a cached representation rather than receiving the full response body again. It is not a server error.

## Upstream failure and recovery exercise

The lab simulated a backend outage by stopping NGINX on the backend, requesting the site through the proxy, and then restarting the backend service. The expected proxy response while the upstream is unavailable is `502 Bad Gateway`; after the backend is restored, the proxy returned `200 OK` again.

```bash
# Backend VM: stop the backend service
systemctl stop nginx

# Proxy VM: request the site (expected 502 during the outage)
curl -i http://127.0.0.1/
tail -n 5 /var/log/nginx/reverse_proxy_error.log

# Backend VM: restore the service
systemctl start nginx
systemctl is-active nginx

# Proxy VM: confirm recovery (expected 200)
curl -I http://127.0.0.1/
```

