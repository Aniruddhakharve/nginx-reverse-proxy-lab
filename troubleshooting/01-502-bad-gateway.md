# Troubleshooting: 502 Bad Gateway

## Symptom

A client receives `502 Bad Gateway` from the reverse proxy.

## Meaning

The proxy could not successfully complete the upstream request. The exact cause must be read from the proxy error log; `502` alone does not identify the root cause.

## Checks

On the proxy VM:

```bash
nginx -t
curl -I http://192.168.93.10/
tail -n 20 /var/log/nginx/reverse_proxy_error.log
```

On the backend VM:

```bash
systemctl is-active nginx
ss -lntp | grep ':80'
```

## Common causes

- Backend NGINX is stopped.
- Backend is not listening on the configured address/port.
- firewalld blocks the proxy source.
- SELinux denies the proxy's outbound connection.
- Upstream IP or port is incorrect.

## Controlled lab reproduction

1. Stop NGINX on the backend: `systemctl stop nginx`.
2. Request through the proxy: `curl -i http://127.0.0.1/` on the proxy VM.
3. Inspect `/var/log/nginx/reverse_proxy_error.log` for the upstream connection failure.
4. Restore the backend: `systemctl start nginx`.
5. Confirm `curl -I http://127.0.0.1/` on the proxy returns `200 OK`.

A connection-refused message commonly indicates that the backend host was reachable but no process accepted the TCP connection on the target port. A timeout more often suggests packet filtering or a network-path issue, but confirm using logs and tests rather than assuming.
