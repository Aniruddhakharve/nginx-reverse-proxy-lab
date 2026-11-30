# Troubleshooting: firewalld and connectivity

## Inspect the active zone

```bash
firewall-cmd --get-active-zones
firewall-cmd --zone=public --list-all
firewall-cmd --permanent --zone=public --list-all
```

Confirm that the VMware interface `ens33` is assigned to the expected zone and compare runtime with permanent rules.

## Backend source-restricted rule

The backend allows TCP/80 from the proxy address `192.168.93.11`:

```bash
firewall-cmd --permanent --zone=public \
  --add-rich-rule='rule family="ipv4" source address="192.168.93.11" port port="80" protocol="tcp" accept'
firewall-cmd --permanent --zone=public --remove-service=http
firewall-cmd --reload
```

Do not repeat the `--add-rich-rule` blindly if it already exists. Inspect first. The final backend policy observed in this lab had the rich rule and did not list the general `http` service.

## Distinguish ICMP from TCP

A Windows test showed `PingSucceeded: True` while `TcpTestSucceeded: False` for `192.168.93.10:80`. This is expected when ICMP remains permitted but HTTP from the Windows host is blocked.

Use:

```powershell
Test-NetConnection 192.168.93.10 -Port 80
Test-NetConnection 192.168.93.11 -Port 80
```

Expected after hardening: direct Windows-to-backend TCP/80 fails; Windows-to-proxy TCP/80 succeeds.

## Runtime vs permanent

A permanent rule change requires `firewall-cmd --reload` before it becomes active in runtime. Always verify both configurations after changes.

## Unreviewed port

The backend showed an existing `8080/tcp` port entry. It was intentionally left unchanged in this lab because its purpose was not identified. Before production use, identify the process/service that needs it and remove the rule if it is unnecessary.
