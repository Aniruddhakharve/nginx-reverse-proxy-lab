# Troubleshooting: NGINX configuration and service

## Configuration test fails

Run:

```bash
nginx -t
```

Read the reported file and line number. Common causes include missing semicolons, unmatched braces, invalid directive placement, duplicate default listeners, incorrect paths, or a referenced log-format name that is undefined or loaded too late.

Print the parsed configuration:

```bash
nginx -T
```

## Service fails to start or reload

```bash
systemctl status nginx
journalctl -u nginx -b --no-pager
```

Check whether another process is listening on the required port:

```bash
ss -lntp | grep ':80'
```

Always validate before applying a new configuration:

```bash
nginx -t && systemctl reload nginx
```

## Service state commands

```bash
systemctl is-active nginx
systemctl is-enabled nginx
systemctl start nginx
systemctl reload nginx
systemctl restart nginx
```

A reload applies configuration gracefully; a restart stops and starts the service. Use the least disruptive operation that suits the change.
