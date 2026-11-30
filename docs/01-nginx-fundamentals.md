# NGINX fundamentals

## What is NGINX?

NGINX (commonly pronounced “Engine-X”) is a web server that can also act as a reverse proxy, load balancer, and HTTP cache. In this lab, the same NGINX software is used in two roles: one instance serves static files, while the other forwards client requests to that backend.

## Web server role

A web server accepts an HTTP request and returns a response. For a static website, NGINX maps the requested URI to a file under the configured document root.

Example from this lab:

- Client requests `http://192.168.93.10/about.html`.
- Backend NGINX uses `root /var/www/nginx-backend;`.
- NGINX looks for `/var/www/nginx-backend/about.html`.
- If the file exists and access is permitted, NGINX returns it.

## NGINX process model

The package configuration uses a master/worker process model:

- The master process reads configuration, manages workers, and performs privileged operations such as binding to a low-numbered port.
- Worker processes handle client connections. The supplied configuration uses `user nginx;` for worker processes.
- `worker_processes auto;` asks NGINX to choose a worker count based on available CPU cores.
- `worker_connections 1024;` sets the maximum number of simultaneous connections each worker can open, subject to OS and other limits.

## Important configuration contexts

- Main context: global directives such as `user`, `worker_processes`, `error_log`, and `pid`.
- `events`: connection-processing settings such as `worker_connections`.
- `http`: HTTP-wide settings, logging formats, MIME types, and virtual servers.
- `server`: a virtual server selected based on the listening address/port and request hostname.
- `location`: request-URI matching and handling rules within a server.

## Main configuration paths on this CentOS Stream 10 lab

| Path | Purpose |
|---|---|
| `/etc/nginx/nginx.conf` | Main configuration file |
| `/etc/nginx/conf.d/` | Included modular configuration files |
| `/etc/nginx/mime.types` | File-extension to MIME-type mapping |
| `/var/log/nginx/` | Access and error logs |
| `/usr/sbin/nginx` | NGINX executable |
| `/run/nginx.pid` | Configured master-process PID file |

The main configuration includes `/etc/nginx/conf.d/*.conf` inside the `http` context. This lab keeps custom server blocks and the custom log format in separate files instead of replacing the vendor-provided main file.

## Useful administration commands

```bash
rpm -q nginx
nginx -v
nginx -t
nginx -T
systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx
systemctl reload nginx
journalctl -u nginx -b --no-pager
```

- `nginx -t` tests configuration syntax and referenced files.
- `nginx -T` tests and prints the complete parsed configuration, including included files.
- `systemctl reload nginx` asks the running service to apply valid configuration gracefully.
- Always run `nginx -t` before a reload after editing configuration.
