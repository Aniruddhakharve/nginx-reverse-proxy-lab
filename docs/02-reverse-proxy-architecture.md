# Reverse proxy architecture

## What is a reverse proxy?

A reverse proxy is a server-side intermediary. Clients connect to the proxy; the proxy makes a separate request to an upstream server and returns the upstream response to the client. The client uses the proxy address and does not need to connect directly to the backend.

## Lab architecture

```mermaid
flowchart TD
    C[Windows client\n192.168.93.1] -->|HTTP :80| P[NGINX reverse proxy\nCentOS Stream 10\n192.168.93.11]
    P -->|proxy_pass / HTTP :80| B[NGINX backend\nCentOS Stream 10\n192.168.93.10]
    B -->|HTML, CSS response| P
    P -->|HTTP response| C
```

## Server roles

| Hostname | Address | Role |
|---|---|---|
| `nginx-backend` | `192.168.93.10` | Serves static website files |
| `nginx-proxy` | `192.168.93.11` | Accepts client requests and proxies them to the backend |
| Windows VMnet8 adapter | `192.168.93.1` | Client used for browser testing |
| VMware NAT gateway | `192.168.93.2` | Default gateway and DNS resolver shown in the lab |

Both CentOS VMs use VMware VMnet8 NAT and subnet `192.168.93.0/24`. The original VMware DHCP pool was `192.168.93.128–192.168.93.254`; the lab addresses `.10` and `.11` were configured outside that pool. In a real network, confirm static addresses are reserved/unallocated before assigning them.

## Request flow

1. The browser sends a request to `http://192.168.93.11/`.
2. The proxy's NGINX server block matches the request on TCP/80.
3. `proxy_pass http://backend_servers;` forwards the request to the upstream group.
4. The upstream group contains `192.168.93.10:80`.
5. Backend NGINX serves the requested file from `/var/www/nginx-backend`.
6. The proxy returns the backend response to the browser.

With the configured `proxy_pass` URL, which has no URI suffix, the request URI is passed to the upstream without replacing it. The browser continues to show the proxy address.

## Why use a reverse proxy?

A reverse proxy provides a single client-facing endpoint and can centralize request routing, TLS termination, access controls, caching, and load balancing. This lab implements request forwarding and a backend access restriction; it does not implement TLS termination or multiple-backend load balancing.
