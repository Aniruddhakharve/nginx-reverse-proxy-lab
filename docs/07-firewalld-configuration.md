# firewalld configuration

## Baseline

Both CentOS Stream 10 VMs had firewalld active. The VMware interface `ens33` was assigned to the `public` zone.

Useful inspection commands:

```bash
systemctl is-active firewalld
firewall-cmd --get-active-zones
firewall-cmd --zone=public --list-all
firewall-cmd --permanent --zone=public --list-all
```

## Runtime and permanent rules

- Runtime configuration is currently active.
- Permanent configuration is stored for future reloads/restarts.
- `--permanent` changes the saved configuration; `firewall-cmd --reload` applies it to runtime.

## Proxy VM: allow client HTTP

On `nginx-proxy`, HTTP was enabled in the `public` zone:

```bash
firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --reload
firewall-cmd --zone=public --query-service=http
firewall-cmd --permanent --zone=public --query-service=http
```

The predefined `http` service allows TCP port 80. It is more self-documenting than a bare port entry.

## Backend VM: permit HTTP only from the proxy

On `nginx-backend`, a source-restricted rich rule was added:

```bash
firewall-cmd --permanent --zone=public \
  --add-rich-rule='rule family="ipv4" source address="192.168.93.11" port port="80" protocol="tcp" accept'
```

The general HTTP service was then removed and the firewall reloaded:

```bash
firewall-cmd --permanent --zone=public --remove-service=http
firewall-cmd --reload
firewall-cmd --zone=public --list-all
```

The final observed rule was:

```text
rule family="ipv4" source address="192.168.93.11" port port="80" protocol="tcp" accept
```

The general `http` service was absent from the backend's public-zone services list. The pre-existing `8080/tcp` explicit port entry was left unchanged during this lab because its purpose had not yet been identified. Inspect it before treating the VM as production-hardened; do not assume it is required by NGINX.

## Validate the access boundary

From `nginx-proxy`:

```bash
curl -I http://192.168.93.10/
```

Expected: `200 OK`.

From the Windows VMnet8 host:

```powershell
Test-NetConnection 192.168.93.10 -Port 80
```

Expected: `TcpTestSucceeded : False` after the backend source restriction is active. Ping may still succeed because ICMP and TCP port 80 are different protocols.

The client-facing proxy remains reachable at `192.168.93.11:80`.

## Security scope

This is a lab-level source restriction on a private NAT network. A production design should also consider network segmentation, host-level policy, HTTPS/TLS, monitoring, and a clear inventory of every allowed port.
