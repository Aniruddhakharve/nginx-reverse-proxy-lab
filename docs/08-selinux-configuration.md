# SELinux configuration

## Baseline

Both VMs were verified with SELinux enabled and in `Enforcing` mode:

```bash
getenforce
sestatus
```

The lab did not disable SELinux or switch it to permissive mode to make NGINX work.

## Static website labels on the backend

The backend website lives under `/var/www/nginx-backend`. The observed SELinux type on the website directory and files was `httpd_sys_content_t`.

Apply the default policy label recursively:

```bash
restorecon -Rv /var/www/nginx-backend
ls -lZR /var/www/nginx-backend
```

`httpd_sys_content_t` is the relevant type for web-server-readable static content. Linux file permissions and SELinux policy are separate access-control layers; both must permit access.

The lab used `root:root` ownership, directory mode `755`, and file mode `644`. The NGINX worker account needs read/traverse access, not write access to static site files.

## Reverse proxy upstream connections

On `nginx-proxy`, the boolean was initially off:

```bash
getsebool httpd_can_network_connect
```

It was enabled persistently:

```bash
setsebool -P httpd_can_network_connect on
getsebool httpd_can_network_connect
```

`httpd_can_network_connect` permits the relevant HTTPD policy domain to initiate network connections. This is required for the NGINX reverse proxy to connect to its upstream backend under the policy used by this lab.

## Troubleshooting denials

If SELinux appears to block an operation, inspect AVC denials rather than disabling SELinux:

```bash
ausearch -m AVC -ts recent
```

Also inspect labels with `ls -Z` and expected labels with `matchpathcon`. Use targeted labels/booleans appropriate to the operation.
