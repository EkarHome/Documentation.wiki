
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

```ini
# ============================================================
# Ekar Home Improvement - Hardened Nginx Config
# ============================================================

# ============================================================
# GeoIP2: Country (US) allow
# ============================================================
geoip2 /usr/share/GeoIP/GeoLite2-City.mmdb {
    $geoip2_country_code country iso_code;
}

# ============================================================
# Maps
# ============================================================

# WebSocket: set Connection header only when Upgrade is present
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

# Detect ACME challenge requests (for Certbot renewals)
map $request_uri $is_acme_challenge {
    default 0;
    ~^/\.well-known/acme-challenge/ 1;
}

# "Is US?"
map $geoip2_country_code $is_us {
    default 0;
    US      1;
}

# Allow request if (US) OR (ACME challenge)
map "$is_us$is_acme_challenge" $allow_geo_or_acme {
    default 0;
    10 1;   # US + not ACME
    11 1;   # US + ACME
    01 1;   # Not US + ACME (allow for Certbot)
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

# ============================================================
# Global hardening (http context)
# ============================================================

# Hide nginx version
server_tokens off;

# Basic anti-slowloris tuning
client_header_timeout 10s;
client_body_timeout   10s;
send_timeout          10s;
keepalive_timeout     65s;

# Request/connection limiting zones
limit_req_zone  $binary_remote_addr  zone=rl_general:10m  rate=10r/s;
limit_req_zone  $binary_remote_addr  zone=rl_admin:10m    rate=3r/s;
limit_conn_zone $binary_remote_addr  zone=conn_per_ip:10m;

# ============================================================
# HTTP (80): ACME allowed, everything else redirected to HTTPS
# ============================================================

# Root + www -> HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name ekarhomeimprovement.com www.ekarhomeimprovement.com;

    # Allow ACME challenge over HTTP (Certbot)
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/html;
        allow all;
        try_files $uri =404;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# Admin -> HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name admin.ekarhomeimprovement.com;

    # Allow ACME challenge over HTTP (Certbot)
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/html;
        allow all;
        try_files $uri =404;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# ============================================================
# HTTPS: Main site (Next.js @ 127.0.0.1:3000)
# ============================================================
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;

    server_name ekarhomeimprovement.com www.ekarhomeimprovement.com;

    # ---- GeoIP allow (US-only) BUT allow ACME challenge paths ----
    if ($allow_geo_or_acme = 0) { return 403; }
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

    # HSTS (removed "preload" to avoid future subdomain foot-gun)
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Security headers (safe baseline)
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    # Limits
    client_max_body_size 25m;
    limit_conn conn_per_ip 30;

    # ---- Block sensitive files / dotfiles (but allow /.well-known) ----
    location ~ /\.(?!well-known) {
        deny all;
    }
    location ~* \.(?:env|log|ini|conf|bak|old|swp|sql|sqlite|gz|zip|tar|tgz)$ {
        deny all;
    }

    # Allow ACME challenge on HTTPS too (optional, harmless)
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/html;
        allow all;
        try_files $uri =404;
    }

    # 🔒 Block direct /admin on the root host
    location ^~ /admin {
        return 404;
    }

    # --- Optional: serve media from disk ---
    location ^~ /media/ {
        alias /var/www/ekar/media/;
        try_files $request_filename =404;
        access_log off;
        expires 30d;
        add_header Cache-Control "public";
    }

    # --- Optional: serve /images from /public/images ---
    location ^~ /images/ {
        root /var/www/ekar/public;
        try_files $uri =404;
        access_log off;
        expires 30d;
        add_header Cache-Control "public";
    }

    # --- Serve /services_disp images (no caching so updates show immediately) ---
    location ^~ /services_disp/ {
        root /var/www/ekar/public;
        try_files $uri =404;
        access_log off;
        expires off;
        add_header Cache-Control "no-cache, no-store, must-revalidate" always;
        add_header Pragma "no-cache" always;
        add_header Expires "0" always;
    }

    # --- Next.js static assets: long immutable cache ---
    location ^~ /_next/static/ {
        # (No rate limit here to avoid slowing legitimate assets)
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

    # --- App (proxy to Next.js) ---
    location / {
        # Apply general rate limit to dynamic traffic
        limit_req zone=rl_general burst=30 nodelay;

        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-Host  $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSockets / upgrades (only when requested)
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        $connection_upgrade;

        # Sensible proxy timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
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

# ============================================================
# HTTPS: Admin subdomain (same Next.js @ 127.0.0.1:3000)
# ============================================================
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;

    server_name admin.ekarhomeimprovement.com;

    # ---- GeoIP allow (US-only) BUT allow ACME challenge paths ----
    if ($allow_geo_or_acme = 0) { return 403; }
    error_page 403 =200 @geo_deny;

    # Block some abusive IPs
    deny 103.69.216.135;
    deny 36.95.215.138;
    deny 103.133.109.99;

    # --- SSL certs for admin (Certbot managed) ---
    ssl_certificate     /etc/letsencrypt/live/admin.ekarhomeimprovement.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/admin.ekarhomeimprovement.com/privkey.pem;

    # --- TLS settings ---
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;
    ssl_protocols TLSv1.2 TLSv1.3;

    # HSTS (removed "preload" to avoid future subdomain foot-gun)
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Security headers (safe baseline)
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    # Limits
    client_max_body_size 25m;
    limit_conn conn_per_ip 20;

    # ---- Block sensitive files / dotfiles (but allow /.well-known) ----
    location ~ /\.(?!well-known) {
        deny all;
    }
    location ~* \.(?:env|log|ini|conf|bak|old|swp|sql|sqlite|gz|zip|tar|tgz)$ {
        deny all;
    }

    # Allow ACME challenge on HTTPS too (optional, harmless)
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/html;
        allow all;
        try_files $uri =404;
    }

    # Compute upstream URI via map; preserve query strings
    location / {
        # Stricter rate limit for admin host
        limit_req zone=rl_admin burst=10 nodelay;

        proxy_pass http://127.0.0.1:3000$admin_proxy_uri$is_args$args;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-Host  $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        $connection_upgrade;

        proxy_connect_timeout 5s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;

        # If upstream tries to redirect to /admin[/...], strip the /admin prefix.
        proxy_redirect ~^/admin$ /;
        proxy_redirect ~^/admin/(.*)$ /$1;
        proxy_redirect ~^https?://[^/]+/admin$ /;
        proxy_redirect ~^https?://[^/]+/admin/(.*)$ /$1;
    }

    # Optional: static cache (map already preserves these)
    location ^~ /_next/static/ {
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