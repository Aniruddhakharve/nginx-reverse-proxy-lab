# Troubleshooting: NGINX logs and HTTP status codes

## Log locations in this lab

| Server | Access log | Error log |
|---|---|---|
| Backend | `/var/log/nginx/backend_access.log` | `/var/log/nginx/backend_error.log` |
| Proxy | `/var/log/nginx/reverse_proxy_access.log` | `/var/log/nginx/reverse_proxy_error.log` |

Use:

```bash
tail -n 20 /var/log/nginx/backend_access.log
tail -n 20 /var/log/nginx/reverse_proxy_access.log
tail -n 20 /var/log/nginx/reverse_proxy_error.log
```

## Useful status codes

| Status | Meaning | Typical lab interpretation |
|---|---|---|
| `200 OK` | Request succeeded | Static file served successfully |
| `304 Not Modified` | Cached representation is still valid | Browser can reuse cached content; not an error |
| `404 Not Found` | Requested resource was not found | `try_files` could not find the URI |
| `502 Bad Gateway` | Proxy/upstream exchange failed | Inspect reverse-proxy error log and backend availability |

## Understand the two client addresses

On the backend log:

- `$remote_addr` was `192.168.93.11`, the proxy's TCP source IP.
- `$http_x_forwarded_for` was `192.168.93.1`, the original Windows client IP forwarded by the proxy.

The custom backend log format was added specifically to make these values visible. The backend should trust forwarded-client headers only from controlled proxies; headers supplied by arbitrary clients can be spoofed.
