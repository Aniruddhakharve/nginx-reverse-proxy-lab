<div align="center">

# NGINX Reverse Proxy Lab

**A two-node NGINX reverse-proxy deployment on CentOS Stream 10**

Builds a client-facing NGINX reverse proxy and a backend web server, then restricts backend HTTP access to the proxy while keeping SELinux Enforcing and preserving the original client IP in backend logs.

![Status](https://img.shields.io/badge/Status-Verified%20Lab-brightgreen?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-v1.0.0-informational?style=for-the-badge)
![License](https://img.shields.io/badge/License-Not%20Specified-lightgrey?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Linux%20System%20Administration-blue?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-CentOS%20Stream%2010%20%7C%20NGINX-informational?style=flat-square)
[![Demo](https://img.shields.io/badge/Demo-View%20Screenshots-238636?style=for-the-badge)](#screenshots--demonstration)

<p><strong>Route. Restrict. Observe. Recover.</strong></p>

<img src="screenshots/05-reverse-proxy-configuration/reverse-proxy-website-from-windows.png" alt="Browser reaching the backend website through the NGINX reverse proxy" width="85%" />

<p>
  <a href="#overview">Overview</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#implementation-walkthrough">Implementation</a> •
  <a href="#screenshots--demonstration">Screenshots</a> •
  <a href="#troubleshooting">Troubleshooting</a> •
  <a href="#roadmap">Roadmap</a>
</p>

</div>

---

## Overview

This hands-on Linux administration lab provisions two CentOS Stream 10 virtual machines on VMware Workstation's VMnet8 NAT network. One VM serves a static website with NGINX; the second VM acts as the only client-facing reverse proxy. The backend firewall is then narrowed so HTTP on TCP/80 is accepted only from the proxy (`192.168.93.11`).

The lab was executed with NGINX `1.26.3` (`nginx-1.26.3-16.el10.x86_64` observed during the exercise). Package versions can change as CentOS repositories are updated.

> **Scope and honesty:** this is a reproducible, security-conscious learning lab—not a production-ready internet deployment. It uses HTTP (not TLS), one backend, static lab IP addresses, and a VMware NAT network. The backend also retains an unexplained `8080/tcp` firewall entry that must be investigated before a production hardening claim.

## What I Built

- **Two-role NGINX topology:** separated the client-facing reverse proxy from the origin web server, each on its own CentOS Stream 10 VM.
- **Modular configuration:** kept the vendor `/etc/nginx/nginx.conf` intact and added site-specific configuration under `/etc/nginx/conf.d/`.
- **Backend static website:** served `index.html`, `about.html`, and CSS from `/var/www/nginx-backend`.
- **Header-aware proxying:** forwarded `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto` to the upstream.
- **SELinux kept Enforcing:** used `restorecon` for expected web-content labels and enabled `httpd_can_network_connect` on the proxy so NGINX could connect upstream—without disabling SELinux.
- **Least-privilege content access:** used `root:root` ownership, `755` directories, and `644` files for static content.
- **Source-restricted backend firewall:** allowed backend TCP/80 from `192.168.93.11` and removed the general `http` service from the backend's public zone.
- **Operational verification:** validated NGINX syntax, checked systemd state and TCP listeners, tested HTTP responses, and inspected access/error logs.
- **Failure and recovery exercise:** intentionally stopped backend NGINX in the isolated lab, diagnosed the resulting `502 Bad Gateway`, then restored the service and verified `200 OK`.

## Tech Stack

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=linux,redhat,nginx,bash,html,css,git)](https://skillicons.dev)

</div>

The icon strip uses supported `skillicons.dev` IDs. The Red Hat icon represents the RHEL-family environment; the actual OS used here is **CentOS Stream 10**, not RHEL.

| Tool / component | Role in this lab |
|---|---|
| VMware Workstation / VMnet8 NAT | Hosts two isolated Linux VMs on the `192.168.93.0/24` lab network |
| CentOS Stream 10 (Coughlan) | Operating system on both backend and proxy VMs |
| NGINX 1.26.3 | Backend HTTP server and client-facing reverse proxy |
| DNF / RPM | Installs NGINX and verifies the package version |
| NetworkManager (`nmcli`) | Configures static IPv4 addresses and the default route |
| `systemd` (`systemctl`) | Enables, starts, reloads, and checks NGINX |
| SELinux | Enforces mandatory access control; web content uses `httpd_sys_content_t` |
| `restorecon` | Restores policy-default SELinux labels on the website directory |
| `firewalld` | Restricts backend TCP/80 to the proxy source address |
| `curl` | Verifies HTTP status codes and proxy-to-backend behavior |
| `ss` | Confirms the listening TCP socket on port 80 |
| `journalctl`, `tail`, `ausearch` | Inspects service events, NGINX logs, and SELinux AVC denials |
| HTML / CSS | Supplies the backend website content |
| Git / GitHub | Tracks configuration, runbook documentation, and lab evidence |

## Architecture

> **SVG rendering note:** GitHub displays repository SVGs as images but does not play SVG animation in its repository viewer. The files below retain pure-SMIL motion for compatible standalone SVG viewers; expect static SVG artwork on GitHub. Each diagram also includes an expandable Mermaid source fallback.

### 1. Two-VM request path and trust boundary

<div align="center"><img src="assets/diagrams/01-lab-architecture.svg" alt="NGINX reverse proxy architecture showing client, proxy, backend, and firewall trust boundary" width="100%" /></div>

<details>
<summary><b>View Mermaid Source Diagram</b></summary>

```mermaid
flowchart LR
    C["Windows browser<br/>192.168.93.1"] -->|"HTTP TCP/80"| P["nginx-proxy<br/>CentOS Stream 10<br/>192.168.93.11"]
    P -->|"proxy_pass / TCP/80"| B["nginx-backend<br/>CentOS Stream 10<br/>192.168.93.10"]
    B -->|"HTML / CSS response"| P
    P -->|"HTTP response"| C
    F["Backend firewalld<br/>allow source .11 only"] -.-> B
    S["SELinux Enforcing<br/>upstream boolean enabled on proxy"] -.-> P
```

</details>

### 2. Forwarded headers and client-IP observability

<div align="center"><img src="assets/diagrams/02-request-flow-and-logging.svg" alt="Request and response flow showing forwarded headers and proxy/backend log addresses" width="100%" /></div>

<details>
<summary><b>View Mermaid Source Diagram</b></summary>

```mermaid
flowchart LR
    C["Browser client<br/>192.168.93.1"] -->|"GET /about.html"| P["NGINX reverse proxy"]
    P -->|"Host, X-Real-IP,<br/>X-Forwarded-For,<br/>X-Forwarded-Proto"| B["Backend NGINX"]
    B -->|"Response"| P
    P -->|"Response"| C
    P -.->|"Proxy access log<br/>remote_addr = 192.168.93.1"| PL["Proxy logs"]
    B -.->|"Backend access log<br/>remote_addr = 192.168.93.11<br/>client_ip = 192.168.93.1"| BL["Backend logs"]
```

</details>

### 3. End-to-end implementation and verification

<div align="center"><img src="assets/diagrams/03-implementation-and-verification.svg" alt="Six-stage NGINX lab workflow from VMware network preparation through security hardening and verification" width="100%" /></div>

<details>
<summary><b>View Mermaid Source Diagram</b></summary>

```mermaid
flowchart TD
    A["1. Prepare VMnet8<br/>static IPs and routing"] --> B["2. Install NGINX<br/>systemd service lifecycle"]
    B --> C["3. Publish backend content<br/>permissions and SELinux labels"]
    C --> D["4. Configure reverse proxy<br/>upstream and forwarded headers"]
    D --> E["5. Apply security controls<br/>SELinux and firewalld"]
    E --> F["6. Verify and operate<br/>curl, sockets, logs, 502 recovery"]
```

</details>

### Lab network inventory

| Component | Hostname / address | Purpose |
|---|---|---|
| Windows host VMnet8 adapter | `192.168.93.1` | Browser / test client |
| Reverse proxy VM | `nginx-proxy` — `192.168.93.11/24` | Only client-facing HTTP endpoint |
| Backend VM | `nginx-backend` — `192.168.93.10/24` | Static website origin |
| VMware NAT gateway / DNS | `192.168.93.2` | Default gateway and resolver |
| Lab subnet | `192.168.93.0/24` | Shared VMnet8 NAT network |
| Observed VMware DHCP pool | `192.168.93.128–192.168.93.254` | Static `.10` and `.11` were outside this pool |

Use these addresses only as reference values. Inspect your actual VMware subnet, DHCP pool, gateway, interface name, and existing hosts before assigning static addresses.

## Implementation Walkthrough

The complete beginner-oriented procedure—including command explanations and the chronological configuration steps—is in **[docs/nginx-reverse-proxy-lab.md](docs/nginx-reverse-proxy-lab.md)**. The following is the short operational map.

### 1. Prepare the two VMs

Set both VM network adapters to the same NAT network. Confirm the interface and NetworkManager profile before applying an address. Reconnecting a profile can interrupt SSH, so use the VMware console for network changes.

```bash
# Inspect the actual interface and connection profile first.
ip -br addr
nmcli device status
nmcli connection show
ip route
getent ahostsv4 example.com
```

Configure the backend and proxy addresses using `nmcli` with the values from your own lab. In this documented environment, the addresses were `192.168.93.10/24` and `192.168.93.11/24`, with gateway/DNS `192.168.93.2`. `getent ahostsv4 example.com` should return one or more IPv4 addresses; the result can vary. This repository does not host a DNS zone or run BIND, so DNS server configuration commands are outside the project scope.

### 2. Install and enable NGINX on both VMs

```bash
sudo dnf install -y nginx
rpm -q nginx
nginx -v
sudo nginx -t
sudo systemctl enable --now nginx
systemctl is-active nginx
```

Expected service state: `active`. The package version observed during this lab was `1.26.3-16.el10`.

Verify that NGINX has a TCP/80 listener:

```bash
sudo ss -lntp | grep ':80'
```

Expected: an NGINX listener on TCP port 80 (IPv4 and, where configured, IPv6).

### 3. Deploy the backend website and configuration

The source website files are in [`site/backend/`](site/backend/). The backend document root used in the VM is `/var/www/nginx-backend`. The following transfer example assumes SSH/SCP is enabled and uses a normal VM account with `sudo` access; it does not require root SSH login. Run the first block from Git Bash at the repository root, replacing the account name.

```bash
VM_ADMIN_USER="your-vm-admin-user"
scp -r site/backend "$VM_ADMIN_USER"@192.168.93.10:/tmp/
scp configs/backend/00-log-format.conf configs/backend/backend.conf \
  "$VM_ADMIN_USER"@192.168.93.10:/tmp/
```

On `nginx-backend`, install the transferred files and apply the read-only content permissions: 

```bash
sudo install -d -o root -g root -m 0755 /var/www/nginx-backend
sudo cp -r /tmp/backend/. /var/www/nginx-backend/
sudo install -o root -g root -m 0644 /tmp/00-log-format.conf /etc/nginx/conf.d/00-log-format.conf
sudo install -o root -g root -m 0644 /tmp/backend.conf /etc/nginx/conf.d/backend.conf
sudo chown -R root:root /var/www/nginx-backend
sudo find /var/www/nginx-backend -type d -exec chmod 755 {} \;
sudo find /var/www/nginx-backend -type f -exec chmod 644 {} \;
sudo restorecon -Rv /var/www/nginx-backend
ls -lZR /var/www/nginx-backend
```

The lab's backend NGINX files are:

- [`configs/backend/backend.conf`](configs/backend/backend.conf) → `/etc/nginx/conf.d/backend.conf`
- [`configs/backend/00-log-format.conf`](configs/backend/00-log-format.conf) → `/etc/nginx/conf.d/00-log-format.conf`

The `00-` prefix ensures the custom `log_format` is loaded before the server block references it. Validate before applying:

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -I http://127.0.0.1/
curl -I http://127.0.0.1/about.html
curl -I http://127.0.0.1/missing.html
```

Expected: existing pages return `200 OK`; the missing page returns `404 Not Found`.

### 4. Configure the reverse proxy

Copy [`configs/reverse-proxy/reverse-proxy.conf`](configs/reverse-proxy/reverse-proxy.conf) to `/etc/nginx/conf.d/reverse-proxy.conf` on `nginx-proxy`. From Git Bash at the repository root, transfer it with the same non-root SSH account used for the backend: 

```bash
VM_ADMIN_USER="your-vm-admin-user"
scp configs/reverse-proxy/reverse-proxy.conf \
  "$VM_ADMIN_USER"@192.168.93.11:/tmp/
```

Then run on `nginx-proxy`: 

```bash
sudo install -o root -g root -m 0644 /tmp/reverse-proxy.conf /etc/nginx/conf.d/reverse-proxy.conf
```

The upstream group points to `192.168.93.10:80`. The proxy forwards the host and client context:

| Header | Configured value | Meaning |
|---|---|---|
| `Host` | `$host` | Preserves the host value selected by the proxy |
| `X-Real-IP` | `$remote_addr` | Address of the client connected to this proxy |
| `X-Forwarded-For` | `$proxy_add_x_forwarded_for` | Maintains the forwarded client-IP chain |
| `X-Forwarded-Proto` | `$scheme` | Original client-to-proxy scheme (`http` in this lab) |

The proxy's SELinux policy boolean was initially off. It was enabled persistently on the proxy VM because NGINX needs to initiate the upstream TCP connection:

```bash
getenforce
getsebool httpd_can_network_connect
sudo setsebool -P httpd_can_network_connect on
getsebool httpd_can_network_connect
```

Expected: SELinux remains `Enforcing`, and the boolean reports `httpd_can_network_connect --> on`. This boolean is a broad policy switch; assess whether a narrower custom policy is appropriate for production.

Validate and reload the proxy:

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -I http://127.0.0.1/
curl -I http://192.168.93.10/
```

Expected: `200 OK` from the proxy and from the proxy-to-backend test.

### 5. Restrict backend HTTP to the proxy

First inspect the active zone and the current runtime/permanent configuration. The documented lab used the `public` zone on `ens33`.

```bash
firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --list-all
sudo firewall-cmd --permanent --zone=public --list-all
```

After confirming the correct zone, the backend was configured to accept IPv4 TCP/80 only from `192.168.93.11`:

```bash
sudo firewall-cmd --permanent --zone=public \
  --add-rich-rule='rule family="ipv4" source address="192.168.93.11" port port="80" protocol="tcp" accept'
sudo firewall-cmd --permanent --zone=public --remove-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-all
```

Only use the `--remove-service=http` line after verifying that this is the intended backend policy and that the proxy-source rich rule exists. Do not remove unrelated rules.

Verify from the proxy VM:

```bash
curl -I http://192.168.93.10/
```

Expected: `200 OK`.

Verify from the Windows host:

```powershell
Test-NetConnection 192.168.93.10 -Port 80
Test-NetConnection 192.168.93.11 -Port 80
```

Expected after hardening: direct Windows-to-backend TCP/80 fails; Windows-to-proxy TCP/80 succeeds. ICMP ping may still work because it is a different protocol from TCP/80.

### 6. Verify logs and service health

```bash
# On the proxy VM
tail -n 10 /var/log/nginx/reverse_proxy_access.log
tail -n 20 /var/log/nginx/reverse_proxy_error.log

# On the backend VM
tail -n 10 /var/log/nginx/backend_access.log
tail -n 20 /var/log/nginx/backend_error.log
```

Expected address interpretation in the backend log:

- `$remote_addr` = `192.168.93.11` — the reverse proxy's TCP source address.
- `client_ip` (`$http_x_forwarded_for`) = `192.168.93.1` — the original Windows client forwarded by the proxy.

The proxy's own access log sees `192.168.93.1` as its client. Its incoming `$http_x_forwarded_for` can be `-` when the browser did not send that header; the proxy adds it to the separate upstream request.

### 7. Investigate service or SELinux failures

```bash
sudo nginx -t
systemctl status nginx
sudo ss -lntp | grep ':80'
journalctl -u nginx -b --no-pager
getenforce
ausearch -m AVC -ts recent
```

Use `nginx -t` before reloads. Use `journalctl` for systemd/service startup failures, NGINX's dedicated error log for proxy failures, and `ausearch` when evidence suggests SELinux denied an operation.

## Environment Variables & Configuration Parameters

<details>
<summary><b>Environment Variables & Configuration Parameters</b></summary>

This lab does not require application `.env` values, AWS account IDs, cloud credentials, or Kubernetes secrets. These are the concrete parameters from the verified VM setup.

| Parameter | Documented lab value | Used by |
|---|---|---|
| Backend hostname | `nginx-backend` | Backend VM |
| Backend IPv4 | `192.168.93.10/24` | NGINX upstream and backend firewall destination |
| Proxy hostname | `nginx-proxy` | Proxy VM |
| Proxy IPv4 | `192.168.93.11/24` | Client endpoint, upstream source allow rule |
| Windows test client | `192.168.93.1` | Browser and forwarded-client log verification |
| VMnet8 gateway / DNS | `192.168.93.2` | Default route and resolver |
| Lab subnet | `192.168.93.0/24` | VMware NAT network |
| Interface / connection profile | `ens33` | NetworkManager |
| HTTP listener | `TCP/80` | Both NGINX nodes |
| Backend document root | `/var/www/nginx-backend` | Backend NGINX |
| Backend virtual host | `/etc/nginx/conf.d/backend.conf` | Backend NGINX |
| Custom log format | `/etc/nginx/conf.d/00-log-format.conf` | Backend NGINX |
| Proxy virtual host | `/etc/nginx/conf.d/reverse-proxy.conf` | Proxy NGINX |
| SELinux mode | `Enforcing` | Both VMs |
| Proxy SELinux boolean | `httpd_can_network_connect=on` | Proxy VM |
| Backend firewall source | `192.168.93.11` | Backend `public` zone rich rule |

**Secret handling:** never commit passwords, private keys, certificates, access tokens, `.env` files, or real AWS account IDs. This lab currently has no cloud credentials. The repository `.gitignore` already excludes common private-key, certificate, `.env`, log, PID, socket, and backup patterns; review it before adding any new secret-bearing file.

</details>

## Repository Structure

The tree below reflects the live `main` branch at the time this README was prepared, plus the new README and the three diagrams delivered with it. `LICENSE` is not present in the current repository, so no MIT license is claimed.

```text
.
├── .gitattributes
├── .gitignore
├── assets/
│   └── diagrams/
│       ├── 01-lab-architecture.svg
│       ├── 02-request-flow-and-logging.svg
│       └── 03-implementation-and-verification.svg
├── configs/
│   ├── backend/
│   │   ├── 00-log-format.conf
│   │   └── backend.conf
│   └── reverse-proxy/
│       └── reverse-proxy.conf
├── docs/
│   └── nginx-reverse-proxy-lab.md
├── README.md
├── screenshots/
│   ├── 01-vmware-backend-network.png
│   ├── 02-backend-server/
│   │   ├── 01-nginx-package-installation.png
│   │   ├── 02-nginx-version.png
│   │   ├── 03-nginx-package-files.png
│   │   ├── 04-nginx-directory-structure.png
│   │   └── 05-nginx-configuration-validation.png
│   ├── 02-vmware-proxy-network.png
│   ├── 03-backend-network-validation.png
│   ├── 03-backend-server/
│   │   ├── 01-custom-website-directory.png
│   │   ├── 01-network-static-ip.png
│   │   ├── 02-nginx-main-configuration.png
│   │   ├── 02-website-files.png
│   │   ├── 03-nginx-configuration-includes.png
│   │   ├── 03-website-permissions.png
│   │   ├── 04-selinux-context-baseline.png
│   │   ├── 04-selinux-website-context.png
│   │   ├── 05-custom-backend-conf.png
│   │   ├── 06-nginx-validation.png
│   │   ├── 07-nginx-service-running.png
│   │   ├── 08-nginx-listening-port.png
│   │   ├── 09-localhost-curl-testing.png
│   │   ├── 10-firewalld-active-zone.png
│   │   ├── 11-firewalld-runtime-before.png
│   │   ├── 12-firewalld-permanent-before.png
│   │   ├── 13-firewalld-add-http-service.png
│   │   ├── 14-firewalld-reload.png
│   │   ├── 15-firewalld-final-runtime-configuration.png
│   │   ├── 16-firewalld-final-permanent-configuration.png
│   │   ├── 17-firewalld-remove-duplicate-port.png
│   │   ├── 18-firewalld-reload-after-cleanup.png
│   │   ├── 19-firewalld-final-runtime.png
│   │   ├── 20-firewalld-final-permanent.png
│   │   ├── 21-backend-ip-curl-homepage.png
│   │   ├── 22-proxy-to-backend-http-test.png
│   │   ├── backend-about-page-from-windows.png
│   │   ├── backend-about-page.png
│   │   └── backend-website-from-windows.png
│   ├── 04-proxy-network-validation.png
│   ├── 04-reverse-proxy-server/
│   │   ├── nginx-proxy-installation.png
│   │   └── proxy-server-temporary-website.png
│   ├── 05-firewalld-selinux-baseline.png
│   ├── 05-reverse-proxy-configuration/
│   │   ├── ADD-REMAINING-EVIDENCE.txt
│   │   ├── backend-forwarded-client-ip-logs.png
│   │   ├── reverse-proxy-about-page-from-windows.png
│   │   ├── reverse-proxy-config-validation.png
│   │   ├── reverse-proxy-local-test.png
│   │   ├── reverse-proxy-website-from-windows.png
│   │   ├── selinux-upstream-connectivity.png
│   │   └── troubleshooting-502-upstream-unavailable.png
│   ├── 06-security-hardening/
│   │   ├── ADD-REMAINING-EVIDENCE.txt
│   │   ├── backend-firewalld-proxy-only-access.png
│   │   ├── reverse-proxy-about-after-hardening.png
│   │   ├── reverse-proxy-homepage-after-hardening.png
│   │   └── troubleshooting-502-upstream-unavailable.png
│   └── 06-vm-connectivity-test.png
├── site/
│   ├── backend/
│   │   ├── about.html
│   │   ├── css/
│   │   │   └── style.css
│   │   └── index.html
│   └── temporary-proxy/
│       └── index.html
└── troubleshooting/
    ├── 01-502-bad-gateway.md
    ├── 02-firewalld-connectivity.md
    ├── 03-selinux-denials.md
    ├── 04-nginx-config-and-service.md
    └── 05-logs-and-http-status.md
```

## Skills Demonstrated

### Linux systems administration

- CentOS Stream 10 package management with DNF and RPM.
- Hostname and static network management using `hostnamectl` and NetworkManager.
- NGINX service lifecycle management through `systemd`.
- Modular configuration using `/etc/nginx/conf.d/*.conf`.
- Linux ownership and permission control (`root:root`, `755`, `644`).

### Network services and reverse proxying

- Client-to-proxy and proxy-to-origin request paths.
- NGINX upstream groups and `proxy_pass`.
- HTTP host and forwarded-client headers.
- TCP listener validation and endpoint testing.
- Differentiating ICMP reachability from TCP port access.

### Security operations

- SELinux `Enforcing` mode and policy-aware file labels.
- `restorecon` for policy-default content labels.
- `semanage fcontext` as an optional mechanism for non-standard document-root paths (not required for the lab's standard `/var/www` path).
- firewalld runtime versus permanent policy.
- Source-restricted rich rules and least-privilege static-content permissions.
- Awareness of trusted-proxy header boundaries and broad SELinux booleans.

### Troubleshooting and operational readiness

- `nginx -t`, `systemctl`, `ss`, `curl`, and `journalctl`.
- Access-log and error-log correlation across proxy and backend.
- SELinux AVC investigation with `ausearch`.
- HTTP `200`, `304`, `404`, and `502` interpretation.
- Controlled fault injection, root-cause diagnosis, and service recovery.

## Screenshots & Demonstration

The gallery below embeds **all 53 PNG screenshots currently tracked in `screenshots/`**. Each phase is collapsed by default to keep the README scannable while preserving the complete lab evidence.

<details>
<summary><b>VMware network and connectivity</b> — 6 screenshots</summary>

<p align="center"><strong>01 Vmware Backend Network</strong><br><img src="screenshots/01-vmware-backend-network.png" alt="01 Vmware Backend Network" width="92%" /></p>

<p align="center"><strong>02 Vmware Proxy Network</strong><br><img src="screenshots/02-vmware-proxy-network.png" alt="02 Vmware Proxy Network" width="92%" /></p>

<p align="center"><strong>03 Backend Network Validation</strong><br><img src="screenshots/03-backend-network-validation.png" alt="03 Backend Network Validation" width="92%" /></p>

<p align="center"><strong>04 Proxy Network Validation</strong><br><img src="screenshots/04-proxy-network-validation.png" alt="04 Proxy Network Validation" width="92%" /></p>

<p align="center"><strong>05 Firewalld Selinux Baseline</strong><br><img src="screenshots/05-firewalld-selinux-baseline.png" alt="05 Firewalld Selinux Baseline" width="92%" /></p>

<p align="center"><strong>06 Vm Connectivity Test</strong><br><img src="screenshots/06-vm-connectivity-test.png" alt="06 Vm Connectivity Test" width="92%" /></p>

</details>

<details>
<summary><b>Backend NGINX installation</b> — 5 screenshots</summary>

<p align="center"><strong>01 Nginx Package Installation</strong><br><img src="screenshots/02-backend-server/01-nginx-package-installation.png" alt="01 Nginx Package Installation" width="92%" /></p>

<p align="center"><strong>02 Nginx Version</strong><br><img src="screenshots/02-backend-server/02-nginx-version.png" alt="02 Nginx Version" width="92%" /></p>

<p align="center"><strong>03 Nginx Package Files</strong><br><img src="screenshots/02-backend-server/03-nginx-package-files.png" alt="03 Nginx Package Files" width="92%" /></p>

<p align="center"><strong>04 Nginx Directory Structure</strong><br><img src="screenshots/02-backend-server/04-nginx-directory-structure.png" alt="04 Nginx Directory Structure" width="92%" /></p>

<p align="center"><strong>05 Nginx Configuration Validation</strong><br><img src="screenshots/02-backend-server/05-nginx-configuration-validation.png" alt="05 Nginx Configuration Validation" width="92%" /></p>

</details>

<details>
<summary><b>Backend website, SELinux and NGINX configuration</b> — 13 screenshots</summary>

<p align="center"><strong>01 Custom Website Directory</strong><br><img src="screenshots/03-backend-server/01-custom-website-directory.png" alt="01 Custom Website Directory" width="92%" /></p>

<p align="center"><strong>01 Network Static Ip</strong><br><img src="screenshots/03-backend-server/01-network-static-ip.png" alt="01 Network Static Ip" width="92%" /></p>

<p align="center"><strong>02 Nginx Main Configuration</strong><br><img src="screenshots/03-backend-server/02-nginx-main-configuration.png" alt="02 Nginx Main Configuration" width="92%" /></p>

<p align="center"><strong>02 Website Files</strong><br><img src="screenshots/03-backend-server/02-website-files.png" alt="02 Website Files" width="92%" /></p>

<p align="center"><strong>03 Nginx Configuration Includes</strong><br><img src="screenshots/03-backend-server/03-nginx-configuration-includes.png" alt="03 Nginx Configuration Includes" width="92%" /></p>

<p align="center"><strong>03 Website Permissions</strong><br><img src="screenshots/03-backend-server/03-website-permissions.png" alt="03 Website Permissions" width="92%" /></p>

<p align="center"><strong>04 Selinux Context Baseline</strong><br><img src="screenshots/03-backend-server/04-selinux-context-baseline.png" alt="04 Selinux Context Baseline" width="92%" /></p>

<p align="center"><strong>04 Selinux Website Context</strong><br><img src="screenshots/03-backend-server/04-selinux-website-context.png" alt="04 Selinux Website Context" width="92%" /></p>

<p align="center"><strong>05 Custom Backend Conf</strong><br><img src="screenshots/03-backend-server/05-custom-backend-conf.png" alt="05 Custom Backend Conf" width="92%" /></p>

<p align="center"><strong>06 Nginx Validation</strong><br><img src="screenshots/03-backend-server/06-nginx-validation.png" alt="06 Nginx Validation" width="92%" /></p>

<p align="center"><strong>07 Nginx Service Running</strong><br><img src="screenshots/03-backend-server/07-nginx-service-running.png" alt="07 Nginx Service Running" width="92%" /></p>

<p align="center"><strong>08 Nginx Listening Port</strong><br><img src="screenshots/03-backend-server/08-nginx-listening-port.png" alt="08 Nginx Listening Port" width="92%" /></p>

<p align="center"><strong>09 Localhost Curl Testing</strong><br><img src="screenshots/03-backend-server/09-localhost-curl-testing.png" alt="09 Localhost Curl Testing" width="92%" /></p>

</details>

<details>
<summary><b>Backend firewalld policy changes</b> — 11 screenshots</summary>

<p align="center"><strong>10 Firewalld Active Zone</strong><br><img src="screenshots/03-backend-server/10-firewalld-active-zone.png" alt="10 Firewalld Active Zone" width="92%" /></p>

<p align="center"><strong>11 Firewalld Runtime Before</strong><br><img src="screenshots/03-backend-server/11-firewalld-runtime-before.png" alt="11 Firewalld Runtime Before" width="92%" /></p>

<p align="center"><strong>12 Firewalld Permanent Before</strong><br><img src="screenshots/03-backend-server/12-firewalld-permanent-before.png" alt="12 Firewalld Permanent Before" width="92%" /></p>

<p align="center"><strong>13 Firewalld Add Http Service</strong><br><img src="screenshots/03-backend-server/13-firewalld-add-http-service.png" alt="13 Firewalld Add Http Service" width="92%" /></p>

<p align="center"><strong>14 Firewalld Reload</strong><br><img src="screenshots/03-backend-server/14-firewalld-reload.png" alt="14 Firewalld Reload" width="92%" /></p>

<p align="center"><strong>15 Firewalld Final Runtime Configuration</strong><br><img src="screenshots/03-backend-server/15-firewalld-final-runtime-configuration.png" alt="15 Firewalld Final Runtime Configuration" width="92%" /></p>

<p align="center"><strong>16 Firewalld Final Permanent Configuration</strong><br><img src="screenshots/03-backend-server/16-firewalld-final-permanent-configuration.png" alt="16 Firewalld Final Permanent Configuration" width="92%" /></p>

<p align="center"><strong>17 Firewalld Remove Duplicate Port</strong><br><img src="screenshots/03-backend-server/17-firewalld-remove-duplicate-port.png" alt="17 Firewalld Remove Duplicate Port" width="92%" /></p>

<p align="center"><strong>18 Firewalld Reload After Cleanup</strong><br><img src="screenshots/03-backend-server/18-firewalld-reload-after-cleanup.png" alt="18 Firewalld Reload After Cleanup" width="92%" /></p>

<p align="center"><strong>19 Firewalld Final Runtime</strong><br><img src="screenshots/03-backend-server/19-firewalld-final-runtime.png" alt="19 Firewalld Final Runtime" width="92%" /></p>

<p align="center"><strong>20 Firewalld Final Permanent</strong><br><img src="screenshots/03-backend-server/20-firewalld-final-permanent.png" alt="20 Firewalld Final Permanent" width="92%" /></p>

</details>

<details>
<summary><b>Backend HTTP and browser verification</b> — 5 screenshots</summary>

<p align="center"><strong>21 Backend Ip Curl Homepage</strong><br><img src="screenshots/03-backend-server/21-backend-ip-curl-homepage.png" alt="21 Backend Ip Curl Homepage" width="92%" /></p>

<p align="center"><strong>22 Proxy To Backend Http Test</strong><br><img src="screenshots/03-backend-server/22-proxy-to-backend-http-test.png" alt="22 Proxy To Backend Http Test" width="92%" /></p>

<p align="center"><strong>Backend About Page From Windows</strong><br><img src="screenshots/03-backend-server/backend-about-page-from-windows.png" alt="Backend About Page From Windows" width="92%" /></p>

<p align="center"><strong>Backend About Page</strong><br><img src="screenshots/03-backend-server/backend-about-page.png" alt="Backend About Page" width="92%" /></p>

<p align="center"><strong>Backend Website From Windows</strong><br><img src="screenshots/03-backend-server/backend-website-from-windows.png" alt="Backend Website From Windows" width="92%" /></p>

</details>

<details>
<summary><b>Reverse-proxy VM preparation</b> — 2 screenshots</summary>

<p align="center"><strong>Nginx Proxy Installation</strong><br><img src="screenshots/04-reverse-proxy-server/nginx-proxy-installation.png" alt="Nginx Proxy Installation" width="92%" /></p>

<p align="center"><strong>Proxy Server Temporary Website</strong><br><img src="screenshots/04-reverse-proxy-server/proxy-server-temporary-website.png" alt="Proxy Server Temporary Website" width="92%" /></p>

</details>

<details>
<summary><b>Reverse-proxy configuration and diagnostics</b> — 7 screenshots</summary>

<p align="center"><strong>Backend Forwarded Client Ip Logs</strong><br><img src="screenshots/05-reverse-proxy-configuration/backend-forwarded-client-ip-logs.png" alt="Backend Forwarded Client Ip Logs" width="92%" /></p>

<p align="center"><strong>Reverse Proxy About Page From Windows</strong><br><img src="screenshots/05-reverse-proxy-configuration/reverse-proxy-about-page-from-windows.png" alt="Reverse Proxy About Page From Windows" width="92%" /></p>

<p align="center"><strong>Reverse Proxy Config Validation</strong><br><img src="screenshots/05-reverse-proxy-configuration/reverse-proxy-config-validation.png" alt="Reverse Proxy Config Validation" width="92%" /></p>

<p align="center"><strong>Reverse Proxy Local Test</strong><br><img src="screenshots/05-reverse-proxy-configuration/reverse-proxy-local-test.png" alt="Reverse Proxy Local Test" width="92%" /></p>

<p align="center"><strong>Reverse Proxy Website From Windows</strong><br><img src="screenshots/05-reverse-proxy-configuration/reverse-proxy-website-from-windows.png" alt="Reverse Proxy Website From Windows" width="92%" /></p>

<p align="center"><strong>Selinux Upstream Connectivity</strong><br><img src="screenshots/05-reverse-proxy-configuration/selinux-upstream-connectivity.png" alt="Selinux Upstream Connectivity" width="92%" /></p>

<p align="center"><strong>Troubleshooting 502 Upstream Unavailable</strong><br><img src="screenshots/05-reverse-proxy-configuration/troubleshooting-502-upstream-unavailable.png" alt="Troubleshooting 502 Upstream Unavailable" width="92%" /></p>

</details>

<details>
<summary><b>Security hardening and post-hardening evidence</b> — 4 screenshots</summary>

<p align="center"><strong>Backend Firewalld Proxy Only Access</strong><br><img src="screenshots/06-security-hardening/backend-firewalld-proxy-only-access.png" alt="Backend Firewalld Proxy Only Access" width="92%" /></p>

<p align="center"><strong>Reverse Proxy About After Hardening</strong><br><img src="screenshots/06-security-hardening/reverse-proxy-about-after-hardening.png" alt="Reverse Proxy About After Hardening" width="92%" /></p>

<p align="center"><strong>Reverse Proxy Homepage After Hardening</strong><br><img src="screenshots/06-security-hardening/reverse-proxy-homepage-after-hardening.png" alt="Reverse Proxy Homepage After Hardening" width="92%" /></p>

<p align="center"><strong>Troubleshooting 502 Upstream Unavailable</strong><br><img src="screenshots/06-security-hardening/troubleshooting-502-upstream-unavailable.png" alt="Troubleshooting 502 Upstream Unavailable" width="92%" /></p>

</details>

## Troubleshooting

Use the focused runbooks rather than disabling security controls or changing firewall policy blindly.

| Symptom / task | Runbook |
|---|---|
| Proxy returns `502 Bad Gateway` | [01 — 502 Bad Gateway](troubleshooting/01-502-bad-gateway.md) |
| Backend or proxy cannot connect on TCP/80 | [02 — firewalld and connectivity](troubleshooting/02-firewalld-connectivity.md) |
| NGINX access denied or upstream blocked by SELinux | [03 — SELinux denials](troubleshooting/03-selinux-denials.md) |
| NGINX syntax, startup, reload, or listener issue | [04 — NGINX config and service](troubleshooting/04-nginx-config-and-service.md) |
| Need to interpret access logs or HTTP status codes | [05 — logs and HTTP status](troubleshooting/05-logs-and-http-status.md) |

**Recommended diagnostic order:** check service state → validate configuration → confirm the listening socket → test the exact network path → inspect firewalld → inspect SELinux AVCs → correlate NGINX access/error logs.

## Security and Operational Considerations

- **Keep SELinux Enforcing.** The lab never disables SELinux or uses permissive mode as a troubleshooting shortcut.
- **Restore expected labels.** Standard static website content under `/var/www` uses `httpd_sys_content_t`; `restorecon -Rv` reapplies policy-default labels.
- **Use `semanage` only when the path requires a persistent custom mapping.** For a non-standard document root such as `/srv/nginx-backend`, first inspect existing custom mappings (`semanage fcontext -l -C`), then add a specific `httpd_sys_content_t` mapping and run `restorecon`. That customization was not needed for this lab.
- **Keep content read-only to workers.** Root owns the static files; NGINX needs read/traverse permissions, not write permissions.
- **Constrain backend ingress.** Backend TCP/80 is accepted from the proxy IP only. Validate the zone and rule before changing a different host.
- **Treat forwarded headers as trusted only from controlled proxies.** A client can spoof forwarded headers if it can bypass the proxy and reach the backend directly.
- **Understand the SELinux network boolean.** `httpd_can_network_connect` is enabled on the proxy for upstream access; evaluate a more narrowly scoped policy for stricter production environments.
- **Audit the existing `8080/tcp` exception.** The lab left this backend firewall entry unchanged because its purpose was not established. Identify its owner and remove it only after confirming it is unused.
- **Do not expose this lab directly to the internet.** It has no HTTPS/TLS configuration, certificate automation, authentication layer, WAF, high-availability backend pool, or central monitoring.
- **Cost and lifecycle:** this project runs on local VMware Workstation VMs and creates no AWS resources or cloud bill. Shut down both VMs when the lab is idle. AWS teardown commands and `terraform destroy` are not applicable to this repository.

### Optional SELinux labeling for a non-standard document root

This is a future-use example, not a command executed in the documented lab. Install the policy utilities if needed, inspect existing local mappings, then define the mapping once:

```bash
sudo dnf install -y policycoreutils-python-utils
sudo semanage fcontext -l -C
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/nginx-backend(/.*)?'
sudo restorecon -Rv /srv/nginx-backend
```

Do not add duplicate mappings blindly. Use the exact path that NGINX is configured to serve.

## Key Learnings

1. A reverse proxy changes the backend's TCP peer: the backend sees the proxy IP as `$remote_addr`; the original client address must be carried in a trusted forwarded header.
2. `proxy_pass` alone is not enough. Network routing, firewalld, SELinux, service state, and NGINX configuration must all permit the request path.
3. SELinux and traditional file permissions are independent controls. A file can have `644` mode and still be denied if its SELinux type is wrong.
4. Runtime and permanent firewalld rules are different states; reload and verify both after changes.
5. A `502` is a symptom, not a root cause. The upstream error log, backend listener, firewall, and SELinux policy identify the actual failure.
6. A successful ping does not mean TCP/80 is reachable, and a browser `304 Not Modified` is a cache validation response—not a server failure.

## Roadmap

### Completed

- [x] Provision two CentOS Stream 10 VMs on VMware VMnet8.
- [x] Assign static backend and proxy IPv4 addresses.
- [x] Install and enable NGINX on both VMs with systemd.
- [x] Deploy a custom backend HTML/CSS website.
- [x] Configure NGINX reverse proxying with an upstream group.
- [x] Forward host, client-IP, and protocol headers.
- [x] Keep SELinux Enforcing and enable upstream network access on the proxy.
- [x] Restrict backend HTTP to the reverse proxy with a firewalld rich rule.
- [x] Verify end-to-end HTTP behavior and backend forwarded-client logging.
- [x] Reproduce, diagnose, and recover from a 502 upstream outage.
- [x] Document the workflow, troubleshooting runbooks, and screenshot evidence.

### Next improvements

- [ ] Identify the backend `8080/tcp` firewall rule and remove it if unused.
- [ ] Add HTTPS/TLS termination and certificate renewal.
- [ ] Add a DNS name and document DNS resolution.
- [ ] Extend the upstream pool to multiple backends and test health/failure behavior.
- [ ] Add centralized log collection, metrics, and alerting.
- [ ] Evaluate a narrower SELinux policy for outbound upstream connections.
- [ ] Add a repository license after choosing the intended reuse terms.

---

## References

- [GitHub repository README guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [NGINX Open Source documentation and README](https://github.com/nginx/nginx)
- [CentOS Stream documentation](https://www.centos.org/centos-stream/)
- [Red Hat SELinux documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/using_selinux/)
- [firewalld documentation](https://firewalld.org/documentation/)
- [Skillicons — supported icon IDs and README usage](https://github.com/tandpfun/skill-icons)

<div align="center">

**Built as a hands-on Linux systems engineering portfolio lab.**

</div>
