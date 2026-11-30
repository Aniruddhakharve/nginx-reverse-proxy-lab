# Lab environment and network preparation

## Prerequisites

- VMware Workstation.
- Two running CentOS Stream 10 (Coughlan) virtual machines.
- Root access or an account with `sudo` privileges.
- Windows host access to the VMnet8 network.

## VM inventory

| Item | Backend VM | Proxy VM |
|---|---|---|
| Hostname | `nginx-backend` | `nginx-proxy` |
| OS | CentOS Stream 10 | CentOS Stream 10 |
| NIC | `ens33` | `ens33` |
| IPv4 | `192.168.93.10/24` | `192.168.93.11/24` |
| Gateway | `192.168.93.2` | `192.168.93.2` |
| DNS | `192.168.93.2` | `192.168.93.2` |
| Network | VMware VMnet8 NAT | VMware VMnet8 NAT |

## Configure hostnames

On the backend VM:

```bash
hostnamectl set-hostname nginx-backend
```

On the proxy VM:

```bash
hostnamectl set-hostname nginx-proxy
```

## Configure static IPv4 with NetworkManager

The connection profile and interface were both named `ens33` in this lab. Run these commands from the VM console because reactivating the connection can interrupt remote sessions.

Backend:

```bash
nmcli connection modify ens33 \
  ipv4.method manual \
  ipv4.addresses 192.168.93.10/24 \
  ipv4.gateway 192.168.93.2 \
  ipv4.dns 192.168.93.2
nmcli connection up ens33
```

Proxy:

```bash
nmcli connection modify ens33 \
  ipv4.method manual \
  ipv4.addresses 192.168.93.11/24 \
  ipv4.gateway 192.168.93.2 \
  ipv4.dns 192.168.93.2
nmcli connection up ens33
```

## Validate addressing and connectivity

```bash
ip -br addr
ip route
nmcli device status
ping -c 4 192.168.93.11   # from backend
ping -c 4 192.168.93.10   # from proxy
getent ahostsv4 example.com
```

Expected: each VM has its planned address, a default route through `192.168.93.2`, working IPv4 name resolution, and basic reachability to the other VM.

A ping test proves ICMP reachability only; it does not prove that a TCP application port is open. Use `curl` or `Test-NetConnection` to test HTTP/TCP.

## Baseline security checks

Run on both VMs:

```bash
getenforce
sestatus
systemctl is-active firewalld
systemctl is-enabled firewalld
```

The lab was performed with SELinux `Enforcing` and firewalld active. Do not disable either service to make NGINX work.
