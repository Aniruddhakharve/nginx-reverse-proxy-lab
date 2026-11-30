# Troubleshooting: SELinux denials

## Keep SELinux enforcing

The lab kept SELinux in `Enforcing` mode on both VMs. Do not make the system permissive or disable SELinux as a workaround for NGINX problems.

## Check website labels

```bash
ls -lZ /var/www/nginx-backend
ls -lZR /var/www/nginx-backend
matchpathcon /var/www/nginx-backend
```

For static website files, the lab used the `httpd_sys_content_t` type.

Apply policy-default labels:

```bash
restorecon -Rv /var/www/nginx-backend
```

`matchpathcon` shows the expected context; `ls -Z` shows the actual label on disk.

## Check upstream network permission on the proxy

```bash
getsebool httpd_can_network_connect
```

The lab's initial result was `off`. It was enabled persistently on the proxy:

```bash
setsebool -P httpd_can_network_connect on
```

Verify:

```bash
getsebool httpd_can_network_connect
```

Expected: `httpd_can_network_connect --> on`.

## Inspect AVC denials

```bash
ausearch -m AVC -ts recent
```

Correlate denial timestamps and process details with the NGINX request and error logs before changing policy.
