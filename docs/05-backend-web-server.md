# Configure the backend NGINX web server

## Backend role

The backend VM is `nginx-backend` at `192.168.93.10`. It hosts static files under `/var/www/nginx-backend` and listens on HTTP TCP/80.

## Website layout

```text
/var/www/nginx-backend/
├── index.html
├── about.html
└── css/
    └── style.css
```

The source files included in this repository are in `site/backend/`.

## Create the document root

```bash
mkdir -p /var/www/nginx-backend/css
```

Copy the repository's `site/backend/` contents into `/var/www/nginx-backend/` on the backend VM, or recreate the files as shown in the lab.

## Ownership, permissions, and SELinux label

The lab used root ownership and read-only access for the NGINX worker account:

```bash
chown -R root:root /var/www/nginx-backend
find /var/www/nginx-backend -type d -exec chmod 755 {} \;
find /var/www/nginx-backend -type f -exec chmod 644 {} \;
restorecon -Rv /var/www/nginx-backend
ls -lZR /var/www/nginx-backend
```

The observed SELinux type was `httpd_sys_content_t`, which is appropriate for static web content that the web server must read. `restorecon` applies the policy's expected label. `matchpathcon` reports the expected label for a path; it does not prove that the label is already present on disk.

## Backend server block

Install `configs/backend/backend.conf` as `/etc/nginx/conf.d/backend.conf` on the backend VM. The server block:

- Listens on IPv4 and IPv6 port 80 and is marked `default_server` for those listeners.
- Matches `nginx-backend` and `192.168.93.10` in `server_name`.
- Serves files from `/var/www/nginx-backend`.
- Uses `index.html` as the directory index.
- Writes access and error logs to backend-specific files.
- Uses `try_files` to serve an existing file/directory or return 404.

## Custom forwarded-client log format

Install `configs/backend/00-log-format.conf` as `/etc/nginx/conf.d/00-log-format.conf`. It defines `backend_with_forwarded`, which adds `$http_x_forwarded_for` and `$host` to the backend access log.

The backend's `access_log` directive selects this named format:

```nginx
access_log /var/log/nginx/backend_access.log backend_with_forwarded;
```

The `00-` prefix ensures the format file is read before `backend.conf` in the lab's included configuration set.

## Validate and start

```bash
nginx -t
systemctl enable --now nginx
systemctl is-active nginx
ss -lntp | grep ':80'
```

## Local verification

```bash
curl -I http://127.0.0.1/
curl -I http://192.168.93.10/
curl -I http://127.0.0.1/about.html
curl -I http://127.0.0.1/missing.html
```

Expected: homepage and About page return `200 OK`; the missing file returns `404 Not Found`.

## Screenshot evidence

![Backend homepage accessed from Windows](../screenshots/03-backend-server/backend-website-from-windows.png)

![Backend About page accessed from Windows](../screenshots/03-backend-server/backend-about-page-from-windows.png)
