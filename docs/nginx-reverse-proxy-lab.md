# NGINX Web Server and Reverse Proxy Lab — CentOS Stream 10

> **One complete, reproducible walkthrough for junior Linux administrators.** Follow this guide from VM preparation through backend hosting, reverse proxy configuration, security hardening, testing, and troubleshooting.

## 1. Lab objectives

In this lab you will:

- Understand NGINX and the difference between a web server and a reverse proxy.
- Prepare two CentOS Stream 10 virtual machines on a shared VMware network.
- Install and manage NGINX using DNF and systemd.
- Host a custom static website on a backend NGINX server.
- Configure a second NGINX server first as a standalone web server and then as a reverse proxy.
- Configure firewalld without disabling it.
- Keep SELinux in Enforcing mode and permit the proxy's upstream connection using the appropriate SELinux boolean.
- Restrict backend HTTP access to the reverse proxy.
- Verify forwarded client IP information in NGINX logs.
- Reproduce and troubleshoot a 502 Bad Gateway, then restore service.

This is a hands-on learning lab on a private VMware NAT network. It is not a complete production deployment: it uses HTTP rather than HTTPS, one backend server, and a source-IP firewall rule.

## 2. NGINX and reverse proxy fundamentals

### What is NGINX?

NGINX (commonly pronounced “Engine-X”) is a web server that can also act as a reverse proxy, load balancer, and HTTP cache. In this lab, the same NGINX software runs in two roles:

1. **Backend web server:** accepts an HTTP request, maps the requested URI to a file under its document root, and returns that file.
2. **Reverse proxy:** accepts the client's HTTP request, makes a separate request to an upstream backend, receives the backend response, and returns that response to the client.

NGINX commonly uses a master/worker process model. The master process reads configuration and manages workers; worker processes handle client connections. The supplied CentOS configuration uses `user nginx;` for worker processes.

### What is a reverse proxy?

A reverse proxy is a server-side intermediary in front of backend servers. The client connects to the proxy address, not directly to the backend. The proxy forwards the request upstream and returns the upstream response. The client continues to use the proxy URL.

A reverse proxy can provide a single client-facing endpoint, request routing, TLS termination, access control, caching, and load balancing. This lab implements request forwarding and backend access restriction; it does not configure TLS termination or multiple-backend load balancing.

## 3. Lab architecture and server inventory

```mermaid
flowchart TD
    C[Windows host browser<br/>192.168.93.1] -->|HTTP TCP/80| P[nginx-proxy<br/>CentOS Stream 10<br/>192.168.93.11]
    P -->|proxy_pass / HTTP TCP/80| B[nginx-backend<br/>CentOS Stream 10<br/>192.168.93.10]
    B -->|HTML and CSS response| P
    P -->|HTTP response| C
```

| Component | Hostname / address | Role |
|---|---|---|
| VM 1 | `nginx-backend` — `192.168.93.10/24` | Backend web server |
| VM 2 | `nginx-proxy` — `192.168.93.11/24` | Client-facing reverse proxy |
| Windows VMnet8 adapter | `192.168.93.1` | Browser test client in this lab |
| VMware NAT gateway / DNS | `192.168.93.2` | Default gateway and DNS resolver |
| Network | VMware VMnet8 NAT — `192.168.93.0/24` | Private lab network |

The VMnet8 DHCP pool in this lab was `192.168.93.128–192.168.93.254`. The static lab addresses `.10` and `.11` were outside that pool. **Before using these example addresses elsewhere, inspect the actual subnet, DHCP pool, gateway, and existing devices. Verify the addresses are unused or reserved. Do not assume another VMware installation uses these values.**

### Prerequisites

- VMware Workstation.
- Two running CentOS Stream 10 (Coughlan) virtual machines.
- Root access or an account with `sudo` privileges on both VMs.
- Windows host access to the VMware VMnet8 network.
- Internet and DNS access from the VMs for package installation.
- This repository cloned or extracted on the Windows host so the `configs/` and `site/` files can be transferred to the VMs.

In VMware Workstation, set both VM network adapters to the same NAT network (VMnet8 in this lab). Ensure **Connected** and **Connect at power on** are selected. In Virtual Network Editor, verify VMnet8's subnet, NAT gateway, DHCP range, and host virtual adapter.

## 4. Phase 1 — Prepare both CentOS VMs

### 4.1 Set hostnames

On VM 1:

```bash
sudo hostnamectl set-hostname nginx-backend
hostnamectl
```

On VM 2:

```bash
sudo hostnamectl set-hostname nginx-proxy
hostnamectl
```

### 4.2 Configure static IPv4 addresses with NetworkManager

The connection profile and network interface were both named `ens33` in this lab. Run these commands from each VM's VMware console because reactivating the connection can interrupt remote access.

On VM 1 (backend):

```bash
sudo nmcli connection modify ens33 \
  ipv4.method manual \
  ipv4.addresses 192.168.93.10/24 \
  ipv4.gateway 192.168.93.2 \
  ipv4.dns 192.168.93.2
sudo nmcli connection up ens33
```

On VM 2 (proxy):

```bash
sudo nmcli connection modify ens33 \
  ipv4.method manual \
  ipv4.addresses 192.168.93.11/24 \
  ipv4.gateway 192.168.93.2 \
  ipv4.dns 192.168.93.2
sudo nmcli connection up ens33
```

If your interface or NetworkManager profile has a different name, identify it with `nmcli device status` and `nmcli connection show`, then use the correct connection profile.

### 4.3 Verify network and security baseline

Run on both VMs:

```bash
ip -br addr
ip route
nmcli device status
getenforce
systemctl is-active firewalld
```

Expected lab values:

- Backend: `192.168.93.10/24`.
- Proxy: `192.168.93.11/24`.
- Default gateway: `192.168.93.2`.
- Interface: `ens33`.
- SELinux: `Enforcing`.
- firewalld: `active`.

Test VM-to-VM reachability. On the backend:

```bash
ping -c 4 192.168.93.11
```

On the proxy:

```bash
ping -c 4 192.168.93.10
```

Check IPv4 DNS resolution on both:

```bash
getent ahostsv4 example.com
```

A successful ping proves ICMP reachability only; it does not prove an application port is open. Use `curl` or a TCP test for HTTP validation.

## 5. Phase 2 — Install NGINX on both VMs

Install NGINX separately on each VM:

```bash
sudo dnf install nginx -y
```

Verify on each VM:

```bash
rpm -q nginx
nginx -v
```

The observed package in this lab was `nginx-1.26.3-16.el10.x86_64` (NGINX 1.26.3). Repository versions can change over time.

Inspect the main configuration:

```bash
cat /etc/nginx/nginx.conf
```

Important settings in the supplied CentOS configuration:

| Directive / context | Purpose |
|---|---|
| `user nginx;` | Runs worker processes as the `nginx` account |
| `worker_processes auto;` | Lets NGINX choose a worker count based on available CPU cores |
| `error_log` | Defines the NGINX error log |
| `pid` | Defines the master process PID file |
| `events` | Contains connection-processing settings |
| `worker_connections 1024;` | Maximum connections each worker can open, subject to OS limits |
| `http` | Contains HTTP-wide settings and virtual servers |
| `include /etc/nginx/conf.d/*.conf;` | Loads our modular configuration files |
| `server` | Defines a virtual server |
| `location` | Defines how matching request URIs are handled |

Do not replace the vendor-provided `nginx.conf` for this lab. Add custom files under `/etc/nginx/conf.d/`.

## 6. Phase 3 — Build the backend website on VM 1

All commands in this section run on **`nginx-backend` (`192.168.93.10`)** unless stated otherwise.

### 6.1 Create the document root and transfer the website files

Create the document root:

```bash
sudo mkdir -p /var/www/nginx-backend
```

The repository contains these source files:

```text
site/backend/
├── index.html
├── about.html
└── css/
    └── style.css
```

From the repository root in Windows Git Bash, transfer the website files (assuming SSH/SCP access to the VM is available):

```bash
scp -r site/backend/. root@192.168.93.10:/var/www/nginx-backend/
```

If root SSH/SCP is not enabled in your environment, use an approved file-transfer method or copy the contents of the repository's `site/backend/` files into the same directory on the VM.

### 6.2 Set ownership, permissions, and SELinux labels

```bash
sudo chown -R root:root /var/www/nginx-backend
sudo find /var/www/nginx-backend -type d -exec chmod 755 {} \;
sudo find /var/www/nginx-backend -type f -exec chmod 644 {} \;
sudo restorecon -Rv /var/www/nginx-backend
```

Why these settings?

- `root` owns the static content; the NGINX worker only needs to read it.
- Directories use mode `755` so the web worker can traverse and read them.
- Files use mode `644` so the web worker can read them but does not need write access.
- `restorecon` applies the SELinux contexts expected by the installed policy.

Verify the labels:

```bash
ls -lZR /var/www/nginx-backend
```

The expected SELinux type for static web content is `httpd_sys_content_t`. Linux file permissions and SELinux policy are separate access-control layers; both must permit access.

### 6.3 Install the backend log format and server block

From the repository root in Windows Git Bash, copy the two configuration files:

```bash
scp configs/backend/00-log-format.conf root@192.168.93.10:/etc/nginx/conf.d/
scp configs/backend/backend.conf root@192.168.93.10:/etc/nginx/conf.d/
```

The installed file `/etc/nginx/conf.d/00-log-format.conf` contains:

```nginx
log_format backend_with_forwarded
    '$remote_addr - [$time_local] "$request" '
    '$status $body_bytes_sent '
    'client_ip="$http_x_forwarded_for" '
    'host="$host"';
```

The installed file `/etc/nginx/conf.d/backend.conf` contains:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name nginx-backend 192.168.93.10;

    root /var/www/nginx-backend;
    index index.html;

    access_log /var/log/nginx/backend_access.log backend_with_forwarded;
    error_log /var/log/nginx/backend_error.log warn;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Explanation of the server-block directives:

| Directive | Purpose |
|---|---|
| `listen 80 default_server;` | Accepts IPv4 HTTP requests and makes this block the default for that listener |
| `listen [::]:80 default_server;` | Accepts IPv6 HTTP requests and makes this block the default for that listener |
| `server_name` | Matches the backend hostname or IP in the Host header |
| `root` | Maps request paths to files under the website directory |
| `index index.html;` | Uses `index.html` for a directory request |
| `access_log` | Writes backend request records using the named custom format |
| `error_log` | Writes backend warnings/errors to a separate file |
| `location /` | Matches normal URI paths beginning with `/` |
| `try_files $uri $uri/ =404;` | Serves an existing file/directory or returns 404 |

The `00-` prefix makes the log-format file load before `backend.conf` under the main configuration's `conf.d/*.conf` include.

### 6.4 Validate, start, and enable NGINX

```bash
sudo nginx -t
sudo systemctl enable --now nginx
systemctl is-active nginx
```

The configuration test must pass before starting the service. `enable --now` enables startup at boot and starts NGINX immediately.

### 6.5 Allow HTTP temporarily for direct backend testing

Inspect the active zone first:

```bash
firewall-cmd --get-active-zones
firewall-cmd --zone=public --list-all
```

In this lab, `ens33` was assigned to the `public` zone. Allow HTTP in that zone:

```bash
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --query-service=http
```

The predefined firewalld `http` service permits TCP port 80. `--permanent` saves the rule; `--reload` applies the saved configuration to runtime.

During the lab, an explicit `80/tcp` rule was also present. Once the predefined `http` service is enabled, that explicit port entry is redundant and can be removed if it exists:

```bash
sudo firewall-cmd --permanent --zone=public --remove-port=80/tcp
sudo firewall-cmd --reload
```

Do not remove unrelated ports until you know why they are present.

### 6.6 Test backend locally and from Windows

On `nginx-backend`:

```bash
curl -I http://127.0.0.1/
curl -I http://192.168.93.10/
curl -I http://127.0.0.1/about.html
curl -I http://127.0.0.1/missing.html
```

Expected: homepage and About page return `200 OK`; the missing file returns `404 Not Found`.

From Windows PowerShell, test TCP/80:

```powershell
Test-NetConnection 192.168.93.10 -Port 80
```

Then open these URLs in a browser:

- `http://192.168.93.10/`
- `http://192.168.93.10/about.html`

The homepage should identify `nginx-backend` and `192.168.93.10`.

![Backend homepage from Windows](../screenshots/03-backend-server/backend-website-from-windows.png)

## 7. Phase 4 — Configure and test NGINX as a standalone server on VM 2

This intermediate step proves that the second VM can serve its own website before it is changed into a reverse proxy.

All commands in this section run on **`nginx-proxy` (`192.168.93.11`)** unless stated otherwise.

### 7.1 Create a temporary proxy website

```bash
sudo mkdir -p /var/www/nginx-proxy
```

The repository includes the temporary page at `site/temporary-proxy/index.html`. From Windows Git Bash, copy it:

```bash
scp site/temporary-proxy/index.html root@192.168.93.11:/var/www/nginx-proxy/
```

Apply permissions and SELinux labels:

```bash
sudo chown -R root:root /var/www/nginx-proxy
sudo chmod 755 /var/www/nginx-proxy
sudo chmod 644 /var/www/nginx-proxy/index.html
sudo restorecon -Rv /var/www/nginx-proxy
```

### 7.2 Create the temporary standalone server block

On `nginx-proxy`, create `/etc/nginx/conf.d/proxy.conf` with this command:

```bash
sudo tee /etc/nginx/conf.d/proxy.conf > /dev/null <<'EOF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name nginx-proxy 192.168.93.11;

    root /var/www/nginx-proxy;
    index index.html;

    access_log /var/log/nginx/proxy_access.log;
    error_log /var/log/nginx/proxy_error.log warn;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

The directives have the same meaning as in the backend server block. This time, `root` points to `/var/www/nginx-proxy`.

### 7.3 Allow HTTP on the proxy VM and start NGINX

```bash
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --reload
sudo nginx -t
sudo systemctl enable --now nginx
systemctl is-active nginx
```

Test:

```bash
curl -I http://127.0.0.1/
curl -I http://192.168.93.11/
```

Both should return `200 OK`. From Windows, open `http://192.168.93.11/` and verify that the page identifies `nginx-proxy`.

![Temporary proxy website](../screenshots/04-reverse-proxy-server/proxy-server-temporary-website.png)

## 8. Phase 5 — Configure SELinux for upstream connections

The proxy's NGINX worker must initiate a network connection to the backend. With SELinux in Enforcing mode, the relevant HTTPD policy boolean must permit this operation.

On **`nginx-proxy`**, inspect the current value:

```bash
getsebool httpd_can_network_connect
```

In this lab it was initially `off`. Enable it persistently:

```bash
sudo setsebool -P httpd_can_network_connect on
getsebool httpd_can_network_connect
```

Expected:

```text
httpd_can_network_connect --> on
```

- `setsebool` changes an SELinux boolean.
- `-P` makes the change persistent across reboots.
- `httpd_can_network_connect` permits the relevant HTTPD policy domain to initiate network connections.
- `on` enables the boolean.

Keep SELinux Enforcing. Do not disable SELinux or set it to Permissive to make proxying work.

![SELinux upstream connectivity setting](../screenshots/05-reverse-proxy-configuration/selinux-upstream-connectivity.png)

## 9. Phase 6 — Replace the temporary site with the reverse proxy

### 9.1 Back up the temporary server block

On `nginx-proxy`:

```bash
sudo mv /etc/nginx/conf.d/proxy.conf /root/proxy.conf.temporary-site.bak
```

This removes the temporary default server block from the included `conf.d` directory while retaining a backup outside that directory.

### 9.2 Install the reverse proxy configuration

From the repository root in Windows Git Bash:

```bash
scp configs/reverse-proxy/reverse-proxy.conf root@192.168.93.11:/etc/nginx/conf.d/
```

The file `/etc/nginx/conf.d/reverse-proxy.conf` contains:

```nginx
upstream backend_servers {
    server 192.168.93.10:80;
}

server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name nginx-proxy 192.168.93.11;

    access_log /var/log/nginx/reverse_proxy_access.log main;
    error_log /var/log/nginx/reverse_proxy_error.log warn;

    location / {
        proxy_pass http://backend_servers;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 9.3 Understand every reverse proxy directive

**Upstream group**

```nginx
upstream backend_servers {
    server 192.168.93.10:80;
}
```

- `upstream` defines a named group of backend servers.
- `backend_servers` is the administrator-selected group name.
- `server 192.168.93.10:80;` identifies the backend address and port.

This lab uses one backend. An upstream group can contain multiple servers in a larger design.

**Proxy server block**

```nginx
listen 80 default_server;
listen [::]:80 default_server;
server_name nginx-proxy 192.168.93.11;
```

The proxy listens on IPv4 and IPv6 HTTP port 80. `default_server` makes this block the default for those listeners. `server_name` lists the proxy hostname and address.

**Logs**

```nginx
access_log /var/log/nginx/reverse_proxy_access.log main;
error_log /var/log/nginx/reverse_proxy_error.log warn;
```

The proxy has its own access and error logs. This keeps proxy-side events separate from backend-side events.

**Location and proxy_pass**

```nginx
location / {
    proxy_pass http://backend_servers;
}
```

The prefix location matches request URIs beginning with `/`. `proxy_pass` forwards them to the named upstream group. Because the `proxy_pass` URL has no replacement URI suffix, the original request URI is passed through.

**Forwarded request headers**

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

| Header | Value | Purpose |
|---|---|---|
| `Host` | `$host` | Passes the request host to the backend |
| `X-Real-IP` | `$remote_addr` | Passes the address of the client connected to this proxy |
| `X-Forwarded-For` | `$proxy_add_x_forwarded_for` | Adds the connecting client address to the forwarded-IP chain |
| `X-Forwarded-Proto` | `$scheme` | Communicates the client-to-proxy scheme (`http` in this lab) |

Forwarded headers are HTTP metadata. Trust them only when requests arrive through known, controlled proxies. This lab reinforces that trust boundary with a backend firewall rule limited to the proxy IP.

### 9.4 Validate and reload

On `nginx-proxy`:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Always validate with `nginx -t` before reloading an edited configuration.

### 9.5 Test locally through the proxy

```bash
curl -sS http://127.0.0.1/ | grep -E 'Welcome to the NGINX Backend Server|192.168.93.10|Backend Origin Server'
curl -I http://127.0.0.1/about.html
```

The homepage response should contain the backend hostname, IP, and role; the About page should return `200 OK`. This shows that the proxy forwards the request instead of serving its old temporary page.

From Windows, browse to:

- `http://192.168.93.11/`
- `http://192.168.93.11/about.html`

The browser URL remains the proxy IP, but the page content identifies `nginx-backend`.

![Reverse proxy homepage after security hardening](../screenshots/06-security-hardening/reverse-proxy-homepage-after-hardening.png)

![Reverse proxy About page after security hardening](../screenshots/06-security-hardening/reverse-proxy-about-after-hardening.png)

## 10. Phase 7 — Harden backend HTTP access with firewalld

Initially, the backend allowed general HTTP access so it could be tested directly from Windows. After the reverse proxy is working, restrict backend TCP/80 so only the reverse proxy can connect.

### 10.1 Add a source-restricted rich rule

Run on **`nginx-backend`**:

```bash
sudo firewall-cmd --permanent --zone=public \
  --add-rich-rule='rule family="ipv4" source address="192.168.93.11" port port="80" protocol="tcp" accept'
```

This allows IPv4 TCP connections from `192.168.93.11` to destination port 80 in the public zone.

### 10.2 Remove the general HTTP service and reload

```bash
sudo firewall-cmd --permanent --zone=public --remove-service=http
sudo firewall-cmd --reload
```

The rich rule remains, while the general HTTP service is removed from the backend public zone.

Verify:

```bash
sudo firewall-cmd --zone=public --list-all
sudo firewall-cmd --permanent --zone=public --list-all
```

The effective configuration should show the rich rule for source `192.168.93.11` and should not show the general `http` service in the backend public-zone services list.

In this lab, an existing explicit `8080/tcp` entry remained after hardening. Its purpose was not identified during the exercise. Audit it on your VM and remove it only after confirming that no application depends on it. Do not call the firewall fully production-hardened while an unexplained port remains open.

### 10.3 Verify the access boundary

From `nginx-proxy`:

```bash
curl -I http://192.168.93.10/
```

Expected: `200 OK`.

From Windows PowerShell:

```powershell
Test-NetConnection 192.168.93.10 -Port 80
Test-NetConnection 192.168.93.11 -Port 80
```

Expected after hardening:

- Direct Windows-to-backend TCP/80: `TcpTestSucceeded : False`.
- Windows-to-proxy TCP/80: `TcpTestSucceeded : True`.

Ping to the backend may still succeed. The rich rule controls TCP port 80; ICMP is separate.

The website must still load through `http://192.168.93.11/`.

![Backend firewall rule allowing HTTP only from proxy](../screenshots/06-security-hardening/backend-firewalld-proxy-only-access.png)

## 11. Phase 8 — Verify forwarded client IP information in logs

### 11.1 Inspect the proxy access log

On `nginx-proxy`:

```bash
tail -n 10 /var/log/nginx/reverse_proxy_access.log
```

The proxy log showed the Windows VMnet8 client address `192.168.93.1` as `$remote_addr`.

The proxy log's `$http_x_forwarded_for` field was `-` because the browser connected directly to the proxy and did not send that header itself. The proxy creates or updates the forwarded header on the outgoing upstream request using `proxy_set_header`.

### 11.2 Inspect the backend access log

On `nginx-backend`:

```bash
tail -n 10 /var/log/nginx/backend_access.log
```

The custom backend log format records:

- `$remote_addr`: the TCP peer connecting to the backend, which is the proxy (`192.168.93.11`).
- `$http_x_forwarded_for`: the original client address forwarded by the proxy (`192.168.93.1` in this lab).
- `$host`: the host value passed through the proxy (`192.168.93.11` in this lab).

An observed entry from the lab:

```text
192.168.93.11 - [30/Nov/2026:18:47:36 +0530] "GET / HTTP/1.0" 304 0 client_ip="192.168.93.1" host="192.168.93.11"
```

This demonstrates why the backend can see two different IP values: the TCP connection comes from the proxy, while the forwarded header carries the original client IP.

![Backend log showing forwarded client IP](../screenshots/05-reverse-proxy-configuration/backend-forwarded-client-ip-logs.png)

### 11.3 Understand the HTTP status codes observed

| Status | Meaning in this lab |
|---|---|
| `200 OK` | Request succeeded and content was returned |
| `304 Not Modified` | Browser cache can reuse its stored representation; this is not an error |
| `404 Not Found` | Requested file does not exist under the configured document root |
| `502 Bad Gateway` | Proxy could not obtain a valid response from the upstream backend |

## 12. Phase 9 — Simulate and troubleshoot 502 Bad Gateway

This controlled exercise demonstrates an upstream outage and recovery. Do not leave the backend service stopped after the exercise.

### 12.1 Stop backend NGINX

On `nginx-backend`:

```bash
sudo systemctl stop nginx
```

### 12.2 Request the site through the proxy

On `nginx-proxy`:

```bash
curl -i http://127.0.0.1/
tail -n 5 /var/log/nginx/reverse_proxy_error.log
```

Expected: HTTP `502 Bad Gateway`. The error log should contain an upstream connection error similar to `connect() failed (111: Connection refused) while connecting to upstream`.

Why? NGINX on the proxy is running, but the backend service is stopped and cannot accept the upstream connection.

### 12.3 Restore the backend

On `nginx-backend`:

```bash
sudo systemctl start nginx
systemctl is-active nginx
```

Expected: `active`.

On `nginx-proxy`, retry:

```bash
curl -I http://127.0.0.1/
```

Expected: HTTP `200 OK`.

This completes the failure-and-recovery test.

![502 upstream unavailable troubleshooting evidence](../screenshots/05-reverse-proxy-configuration/troubleshooting-502-upstream-unavailable.png)

## 13. Troubleshooting reference

Use this order: check the service, validate NGINX syntax, verify the listener, test the correct network path, inspect firewalld, then inspect SELinux denials and NGINX logs. Do not immediately disable security controls.

| Symptom | Likely area | Useful checks |
|---|---|---|
| NGINX fails to start/reload | Syntax, duplicate listener, missing file | `nginx -t`, `journalctl -u nginx -b --no-pager` |
| Connection refused | Service stopped or nothing listening | `systemctl status nginx`, `ss -lntp` |
| Timeout | Network route or firewall | `ip route`, firewalld zone/rules, TCP test |
| 403 Forbidden | File permissions or SELinux label | `ls -lZ`, `ls -ldZ`, `ausearch -m AVC -ts recent` |
| 404 Not Found | Wrong root or missing URI file | Check `root`, `index`, and requested file |
| 502 Bad Gateway | Upstream unavailable or denied | Proxy error log, backend service, firewall, SELinux |
| Wrong/default website | Conflicting server blocks | `nginx -T`; inspect `listen`, `default_server`, and `conf.d` files |

### Essential diagnostics

On the affected VM:

```bash
nginx -t
systemctl status nginx
ss -lntp | grep ':80'
journalctl -u nginx -b --no-pager
tail -n 20 /var/log/nginx/error.log
```

For the proxy-specific error log:

```bash
tail -n 20 /var/log/nginx/reverse_proxy_error.log
```

For SELinux denials:

```bash
getenforce
ausearch -m AVC -ts recent
```

For firewall inspection:

```bash
firewall-cmd --get-active-zones
firewall-cmd --zone=public --list-all
firewall-cmd --permanent --zone=public --list-all
```

For backend HTTP access from the proxy:

```bash
curl -I http://192.168.93.10/
```

## 14. Final validation checklist

- [ ] Both VMs use the intended static IP addresses and can reach each other.
- [ ] SELinux remains Enforcing on both VMs.
- [ ] firewalld remains active on both VMs.
- [ ] Backend NGINX is enabled and active.
- [ ] Proxy NGINX is enabled and active.
- [ ] Backend homepage and About page return `200 OK` when tested locally.
- [ ] Proxy homepage and About page return backend content.
- [ ] Windows can reach proxy TCP/80.
- [ ] Windows cannot reach backend TCP/80 directly after hardening.
- [ ] Proxy can still reach backend TCP/80 after hardening.
- [ ] Backend log records proxy IP and forwarded client IP.
- [ ] Simulated 502 was diagnosed and backend service restored.
- [ ] Any unexplained firewall ports (including the lab's `8080/tcp` entry) have been investigated.

## 15. Repository files used by this guide

These files provide the configuration and website source used in the lab:

```text
configs/
├── backend/
│   ├── 00-log-format.conf
│   └── backend.conf
└── reverse-proxy/
    └── reverse-proxy.conf

site/
├── backend/
│   ├── index.html
│   ├── about.html
│   └── css/style.css
└── temporary-proxy/
    └── index.html

screenshots/
├── 03-backend-server/
├── 04-reverse-proxy-server/
├── 05-reverse-proxy-configuration/
└── 06-security-hardening/
```

The configuration files in `configs/` should be copied to the paths specified in this guide. The website files in `site/` are source files for the document roots on the VMs.

## 16. Lab outcome

At completion, a browser accesses the application through the proxy at `192.168.93.11`. The proxy forwards requests to the backend at `192.168.93.10`. The backend serves the static website, the firewall permits backend HTTP only from the proxy, SELinux remains Enforcing, and logs show both the proxy connection IP and the forwarded original client IP.

The key lesson is that a working reverse proxy depends on more than `proxy_pass`: correct server selection, network reachability, firewalld policy, SELinux permission, file labels, valid NGINX configuration, and useful logs all matter.
