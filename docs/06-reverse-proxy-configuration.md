# Configure NGINX as a reverse proxy

## Proxy role

The proxy VM is `nginx-proxy` at `192.168.93.11`. It accepts client HTTP requests on TCP/80 and forwards them to the backend at `192.168.93.10:80`.

## Remove the temporary static-site server block

During the initial proxy VM validation, a temporary standalone website was configured in `/etc/nginx/conf.d/proxy.conf`. It was backed up before the reverse-proxy configuration was installed:

```bash
mv /etc/nginx/conf.d/proxy.conf /root/proxy.conf.temporary-site.bak
```

The temporary website source is retained in `site/temporary-proxy/` as a record of the initial validation step.

## Reverse proxy configuration

Install `configs/reverse-proxy/reverse-proxy.conf` as `/etc/nginx/conf.d/reverse-proxy.conf` on `nginx-proxy`.

### `upstream`

```nginx
upstream backend_servers {
    server 192.168.93.10:80;
}
```

The `upstream` block names a group of backend servers. `backend_servers` is an administrator-chosen group name. The `server` directive identifies the backend address and port. The group has one server in this lab; NGINX can use upstream groups with multiple servers for load balancing in a larger design.

### Proxy virtual server

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name nginx-proxy 192.168.93.11;
    ...
}
```

The block listens on IPv4 and IPv6 HTTP port 80. `default_server` makes this block the default for those listeners. `server_name` lists the proxy hostname and address.

### Logs

```nginx
access_log /var/log/nginx/reverse_proxy_access.log main;
error_log /var/log/nginx/reverse_proxy_error.log warn;
```

This separates proxy-side access and error evidence from the backend logs.

### `location` and `proxy_pass`

```nginx
location / {
    proxy_pass http://backend_servers;
    ...
}
```

The prefix location matches requests beginning with `/`. `proxy_pass` forwards them to the named upstream group. Because the `proxy_pass` URL does not include a replacement URI suffix, the original request URI is passed through.

### Forwarded request headers

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

| Header | Value | Purpose |
|---|---|---|
| `Host` | `$host` | Passes the request host to the backend |
| `X-Real-IP` | `$remote_addr` | Passes the IP of the client connected to this proxy |
| `X-Forwarded-For` | `$proxy_add_x_forwarded_for` | Adds the connecting client IP to the forwarded-IP chain |
| `X-Forwarded-Proto` | `$scheme` | Communicates the original request scheme (`http` in this lab) |

Forwarded headers are only trustworthy when the backend accepts traffic from known, controlled proxies. This lab reinforces that boundary with a backend firewall rule limited to the proxy IP.

## Enable the SELinux upstream permission

On `nginx-proxy`:

```bash
getsebool httpd_can_network_connect
setsebool -P httpd_can_network_connect on
getsebool httpd_can_network_connect
```

The observed initial state was `off`; after the persistent change it was `on`. The `-P` option makes the boolean persistent across reboots. Keep SELinux in `Enforcing` mode.

## Validate and reload

```bash
nginx -t
systemctl reload nginx
```

A successful `nginx -t` must precede the reload.

## Functional tests

On the proxy VM:

```bash
curl -I http://127.0.0.1/
curl -I http://127.0.0.1/about.html
```

The homepage content returned through localhost identifies `nginx-backend` and `192.168.93.10`, demonstrating that the proxy is forwarding rather than serving its previous temporary page.

From Windows, browse to `http://192.168.93.11/` and `http://192.168.93.11/about.html`. The browser address remains the proxy IP while the returned content is the backend website.

## Screenshot evidence

![Reverse proxy homepage](../screenshots/06-security-hardening/reverse-proxy-homepage-after-hardening.png)

![Reverse proxy About page](../screenshots/06-security-hardening/reverse-proxy-about-after-hardening.png)
