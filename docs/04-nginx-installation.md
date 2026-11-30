# Install NGINX on both CentOS Stream 10 VMs

## Package source and observed version

This lab used the CentOS Stream 10 AppStream package. On both VMs, the observed package was `nginx-1.26.3-16.el10.x86_64` and `nginx -v` reported `nginx/1.26.3`. Package versions can change as repositories are updated.

## Check and install

```bash
rpm -q nginx
dnf info nginx
dnf install nginx -y
```

The backend and proxy VMs were installed separately. The transaction on the proxy also installed dependencies such as `nginx-core`, `nginx-filesystem`, and `centos-logos-httpd`.

## Verify

```bash
rpm -q nginx
nginx -v
rpm -qi nginx
rpm -ql nginx
```

`rpm -q` checks whether a package is installed; `nginx -v` prints the binary version; `rpm -qi` displays package metadata; and `rpm -ql` lists files installed by the RPM.

## Inspect configuration layout

```bash
ls -l /etc/nginx/
ls -l /etc/nginx/conf.d/
cat /etc/nginx/nginx.conf
```

The main configuration includes `/etc/nginx/conf.d/*.conf` from within the `http` context. The lab adds custom virtual-server configuration in this directory and leaves the distribution's main file intact.

## Service lifecycle

```bash
nginx -t
systemctl enable --now nginx
systemctl is-active nginx
systemctl is-enabled nginx
systemctl reload nginx
```

The lab deliberately validates configuration before starting or reloading NGINX. `enable --now` both enables boot-time startup and starts the service immediately. A reload applies a valid configuration without the abrupt interruption associated with stopping the service.
