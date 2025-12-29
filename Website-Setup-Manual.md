
### Install and harden Nginx

```bash
sudo apt update
sudo apt -y install nginx
```
Start and enable Nginx
```bash
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```
Confirm what’s publicly listening
```bash
sudo ss -tulpn | grep -E 'nginx|:80|:443' || true
```
Turn off version leakage
```bash
sudo nano /etc/nginx/conf.d/00-hardening.conf
```

```ini
server_tokens off;
```

Create reusable security headers snippet
```bash
sudo nano /etc/nginx/snippets/security-headers.conf
```

```ini
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

### Prepare nodejs environment

```bash
sudo mkdir -p /var/www/ekar
apt update && apt upgrade -y
apt install -y git build-essential curl unzip
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
node -v && npm -v
id web 2>/dev/null || adduser --system --group --home /var/www/ekar web
chown -R web:web /var/www/ekar
sudo -u web rm -rf /var/www/ekar/.next
chmod -R u+rwX /var/www/ekar
```

copy ekar files to /var/www/ekar



```bash
sudo -u web -H npm ci
sudo -u web -H npm run build
nano /etc/systemd/system/ekar.service
```
```ini
[Unit]
Description=Ekar Next.js App
After=network.target

[Service]
Type=simple
WorkingDirectory=/var/www/ekar
User=web
Group=web
Environment=NODE_ENV=production
Environment=PORT=3000
Environment=PATH=/usr/local/bin:/usr/bin:/bin
ExecStart=/usr/bin/npm run start --silent
Restart=on-failure
RestartSec=3
KillSignal=SIGINT
TimeoutStopSec=10
SyslogIdentifier=ekar

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now ekar
systemctl status ekar --no-pager
curl -I http://127.0.0.1:3000/

```

copy certs /etc/ssl/certs/ from main branch
copy keys /etc/ssl/private/ from main branch

```bash
chown root:root /etc/ssl/certs/ekarhomeimprovement.crt
chown root:root /etc/ssl/private/ekarhomeimprovement.key
chmod 644 /etc/ssl/certs/ekarhomeimprovement.crt
chmod 600 /etc/ssl/private/ekarhomeimprovement.key
nano /etc/nginx/sites-available/ekar
```
```ini
# ============================================================
# GeoIP2: Country (US) allow
# ============================================================
geoip2 /usr/share/GeoIP/GeoLite2-City.mmdb {
    $geoip2_country_code country iso_code;
}

# ============================================================
# Map for admin host: prefix upstream path with /admin
# while keeping the browser URL untouched.
# ============================================================
map $uri $admin_proxy_uri {
    # Default: prefix with /admin
    default                                        /admin$uri;

    # Do NOT prefix if it already starts with /admin
    ~^/admin(?:/|$)                                $uri;

    # Do NOT prefix Next static/data, images, media, common root assets, or APIs
    ~^/_next/static/                               $uri;
    ~^/_next/image/                                $uri;
    ~^/_next/data/                                 $uri;
    ~^/images/                                     $uri;
    ~^/media/                                      $uri;
    ~^/(?:favicon\.ico|robots\.txt|sitemap\.xml|manifest\.json)$  $uri;
    ~^/api/                                        $uri;

    # Root path → /admin  (no trailing slash to avoid canonical slash flips)
    /                                              /admin;
}

# ===================================================================
# HTTP -> HTTPS redirect for root, www, and admin subdomain
# ===================================================================
server {
    if ($host = admin.ekarhomeimprovement.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80;
    listen [::]:80;
    server_name ekarhomeimprovement.com www.ekarhomeimprovement.com admin.ekarhomeimprovement.com;

    # Block some abusive IPs
    deny 103.69.216.135;
    deny 36.95.215.138;
    deny 103.133.109.99;

    return 301 https://$host$request_uri;
}

# ===================================================================
# HTTPS: Main site (Next.js @ 127.0.0.1:3000)
# ===================================================================
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name ekarhomeimprovement.com www.ekarhomeimprovement.com;

    # 🔒 Allow only US; everyone else hits 403 which we remap to a friendly page (200)
    if ($geoip2_country_code != "US") { return 403; }
    error_page 403 =200 @geo_deny;

    # Block some abusive IPs
    deny 103.69.216.135;
    deny 36.95.215.138;
    deny 103.133.109.99;

    # --- SSL certs for root domain (yours) ---
    ssl_certificate     /etc/ssl/certs/ekarhomeimprovement.crt;
    ssl_certificate_key /etc/ssl/private/ekarhomeimprovement.key;

    # --- TLS settings ---
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;
    ssl_protocols TLSv1.2 TLSv1.3;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    client_max_body_size 25m;

    # 🔒 Block direct /admin on the root host (prod enforcement)
    location ^~ /admin {
        return 404;
    }

    # --- Optional: serve media from disk ---
    location ^~ /media/ {
        alias /var/www/ekar/media/;
        try_files $uri =404;
        access_log off;
        expires 30d;
        add_header Cache-Control "public";
    }

    # --- Optional: serve /images from /public/images ---
    location ~* ^/images/(.*)$ {
        root /var/www/ekar/public;
        try_files /images/$1 =404;
        access_log off;
        expires 30d;
        add_header Cache-Control "public";
    }

    # --- App (proxy to Next.js) ---
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-Host  $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        "upgrade";
    }

    # --- Next.js static assets: long immutable cache ---
    location /_next/static/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        expires 1y;
        add_header Cache-Control "public, max-age=31536000, immutable";
        access_log off;
    }

    # Named location used by error_page for geo-deny (serves /public/denied.html)
    location @geo_deny {
        default_type text/html;
        add_header X-Geo-Blocked "US-only" always;
        add_header Cache-Control "no-store" always;
        root /var/www/ekar/public;
        try_files /denied.html =200;
    }

    error_page 500 502 503 504 /50x.html;
    location = /50x.html { root /usr/share/nginx/html; }
}

# ===================================================================
# HTTPS: Admin subdomain (same Next.js @ 127.0.0.1:3000)
# ===================================================================
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name admin.ekarhomeimprovement.com;

    # 🔒 Allow only US; everyone else hits 403 which we remap to a friendly page (200)
    if ($geoip2_country_code != "US") { return 403; }
    error_page 403 =200 @geo_deny;

    # Block some abusive IPs
    deny 103.69.216.135;
    deny 36.95.215.138;
    deny 103.133.109.99;

    # --- SSL certs for admin (Certbot managed) ---
    ssl_certificate /etc/letsencrypt/live/admin.ekarhomeimprovement.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/admin.ekarhomeimprovement.com/privkey.pem; # managed by Certbot

    # --- TLS settings ---
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;
    ssl_protocols TLSv1.2 TLSv1.3;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    client_max_body_size 25m;

    # Compute upstream URI via map; preserve query strings
    location / {
        proxy_pass http://127.0.0.1:3000$admin_proxy_uri$is_args$args;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-Host  $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        "upgrade";

        # If upstream tries to redirect to /admin[/...], strip the /admin prefix.
        proxy_redirect ~^/admin$ /;
        proxy_redirect ~^/admin/(.*)$ /$1;
        proxy_redirect ~^https?://[^/]+/admin$ /;
        proxy_redirect ~^https?://[^/]+/admin/(.*)$ /$1;
    }

    # Optional: static cache (map already preserves these)
    location /_next/static/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        expires 1y;
        add_header Cache-Control "public, max-age=31536000, immutable";
        access_log off;
    }

    # Named location used by error_page for geo-deny (serves /public/denied.html)
    location @geo_deny {
        default_type text/html;
        add_header X-Geo-Blocked "US-only" always;
        add_header Cache-Control "no-store" always;
        root /var/www/ekar/public;
        try_files /denied.html =200;
    }

    error_page 500 502 503 504 /50x.html;
    location = /50x.html { root /usr/share/nginx/html; }
}
```


```bash
ln -sf /etc/nginx/sites-available/ekar /etc/nginx/sites-enabled/ekar
[ -f /etc/nginx/sites-enabled/default ] && rm /etc/nginx/sites-enabled/default
apt -y install ufw
ufw allow OpenSSH
ufw allow "Nginx Full"
ufw --force enable
ufw status
sudo apt install -y postgresql postgresql-contrib
ALTER USER postgres WITH PASSWORD 'Rayan1991';
ALTER USER web WITH PASSWORD 'Ekar2025';
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d admin.ekarhomeimprovement.com --redirect -m [info@ekarhomeimprovement.com](mailto:info@ekarhomeimprovement.com) --agree-tos -n
systemctl status certbot.timer
sudo certbot renew --dry-run
sudo apt install -y libnginx-mod-http-geoip2 geoipupdate mmdb-bin
copy from main branch /etc/GeoIP.conf
sudo mkdir -p /usr/share/GeoIP
sudo geoipupdate -v
ls -lh /usr/share/GeoIP/GeoLite2-City.mmdb
mmdblookup --file /usr/share/GeoIP/GeoLite2-City.mmdb --ip 8.8.8.8 country iso_code
grep -R "geoip2_module" /etc/nginx/modules-enabled /etc/nginx/nginx.conf || true
load_module modules/ngx_http_geoip2_module.so;
cd /var/www/ekar
node scripts/provision-user.js --email [admin@ekarhomeimprovement.com](mailto:admin@ekarhomeimprovement.com) --role superadmin --password "RayanZouheir=2025"
sudo journalctl -u ekar.service -e -f
node scripts/provision-user.js --email [a@b.com](mailto:a@b.com) --role superadmin --password "ab"
psql -U web -d ekar -f database_init/init.sql
```
