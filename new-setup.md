# VPS Setup Manual (Debian 12) — Ekar Next.js + Nginx + PostgreSQL

> **Goal:** Harden a Debian 12 VPS, deploy a Next.js app behind Nginx with PostgreSQL, and support **WinSCP/SFTP uploads** via a safe staging folder.
>
> **Key roles**
> - **root**: initial bootstrap only
> - **ekardeploy**: SSH/SFTP upload user (key-based), uploads to **/var/www/ekar_upload**
> - **web**: runs the Next.js app (systemd service), owns **/var/www/ekar**
> - **www-data**: Nginx worker user (read-only access to selected static folders)
>
> **Important security notes**
> - **Never** put real passwords/keys in this wiki. Use placeholders only.
> - Do **not** store TLS private keys in GitHub repos.
> - Keep secrets in **/etc/ekar/ekar.env** (root-owned).

---

## 1) System verification and updates

```bash
cat /etc/os-release
uname -a

apt update
apt -y full-upgrade
apt -y autoremove --purge
apt -y autoclean
reboot
```

---

## 2) Timezone and time synchronization

```bash
sudo timedatectl set-timezone America/New_York
timedatectl
systemctl status systemd-timesyncd --no-pager
```

---

## 3) Security & system tools installation

```bash
apt -y install sudo curl wget ca-certificates gnupg2 lsb-release
apt -y install ufw fail2ban unattended-upgrades apt-listchanges
apt -y install vim-tiny nano less htop iotop iftop iproute2 dnsutils lsof psmisc
apt -y install rsyslog logrotate
apt -y install rsync
apt -y install openssh-server
```

---

## 4) SSH service and exposure checks

```bash
systemctl enable --now ssh
systemctl status ssh --no-pager
ss -tulpn
```

---

## 5) Disable LLMNR / mDNS (remove port 5355 exposure)

```bash
cp -a /etc/systemd/resolved.conf /etc/systemd/resolved.conf.bak.$(date +%F)
nano /etc/systemd/resolved.conf
```

Add/update:

```ini
[Resolve]
LLMNR=no
MulticastDNS=no
```

Apply:

```bash
systemctl restart systemd-resolved
systemctl status systemd-resolved --no-pager
```

---

## 6) Create non-root SSH user (ekardeploy) + key login

> Replace `ekardeploy` if you want a different SSH user name.

```bash
EUSER=ekardeploy
adduser $EUSER
usermod -aG sudo $EUSER
id $EUSER
```

### On Windows: generate an Ed25519 key pair

```powershell
ssh-keygen -t ed25519 -a 64 -f $env:USERPROFILE\.ssh\ekar_vps_ed25519 -C "ekar@vps"
type $env:USERPROFILE\.ssh\ekar_vps_ed25519.pub
```

### Add your public key on the VPS

```bash
install -d -m 700 -o $EUSER -g $EUSER /home/$EUSER/.ssh
touch /home/$EUSER/.ssh/authorized_keys
chown -R $EUSER:$EUSER /home/$EUSER/.ssh
chmod 700 /home/$EUSER/.ssh
chmod 600 /home/$EUSER/.ssh/authorized_keys
nano /home/$EUSER/.ssh/authorized_keys
```

Paste the public key and save.

Sanity check:

```bash
chown -R $EUSER:$EUSER /home/$EUSER/.ssh
chmod 700 /home/$EUSER/.ssh
chmod 600 /home/$EUSER/.ssh/authorized_keys
```

### Test SSH login (from Windows)

```powershell
ssh -i $env:USERPROFILE\.ssh\ekar_vps_ed25519 -o IdentitiesOnly=yes ekardeploy@YOUR_VPS_IP
```

---

## 7) SSH hardening (keys only, root disabled)

Backup current config:

```bash
cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%F_%H%M%S)
ls -al /etc/ssh/sshd_config*
```

Create hardening override:

```bash
nano /etc/ssh/sshd_config.d/99-hardening.conf
```

Paste (adjust `AllowUsers` if needed):

```ini
# =========================
# SSH Hardening (Debian 12)
# =========================

Protocol 2

# Allow only this user
AllowUsers ekardeploy

# No root login
PermitRootLogin no

# Keys only
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
ChallengeResponseAuthentication no

# Brute-force limits
MaxAuthTries 3
LoginGraceTime 20
MaxSessions 5
MaxStartups 10:30:60

# Reduce attack surface
X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding no

PermitTunnel no
PermitUserEnvironment no

ClientAliveInterval 300
ClientAliveCountMax 2
LogLevel VERBOSE
```

Ensure cloud-init doesn’t re-enable passwords:

```bash
nano /etc/ssh/sshd_config.d/50-cloud-init.conf
```

Set:

```ini
PasswordAuthentication no
```

Disable cloud-init SSH password auth:

```bash
nano /etc/cloud/cloud.cfg.d/99-disable-ssh-passwords.cfg
```

Set:

```ini
ssh_pwauth: false
```

Validate and reload:

```bash
sshd -t
systemctl reload ssh
systemctl status ssh --no-pager
sshd -T | egrep -i 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|allowusers|allowtcpforwarding'
```

---

## 8) Firewall (UFW)

> **Important:** Do NOT use `ufw allow OpenSSH` if you’re moving SSH off port 22.
> We will allow port 22 temporarily, then remove it after confirming the new port.

```bash
ufw default deny incoming
ufw default allow outgoing

ufw allow 22/tcp comment 'SSH temporary'
ufw allow 49222/tcp comment 'SSH new port'
ufw allow 80/tcp comment 'HTTP'
ufw allow 443/tcp comment 'HTTPS'

ufw enable
ufw status verbose
```

---

## 9) Change SSH port safely (to 49222)

Edit the hardening file (temporary dual-port):

```bash
nano /etc/ssh/sshd_config.d/99-hardening.conf
```

Add at the top:

```ini
# TEMP: listen on both ports until verified
Port 22
Port 49222
```

Keep forwarding disabled:

```ini
AllowTcpForwarding no
```

Validate and reload:

```bash
sshd -t
systemctl reload ssh
ss -tulpn | grep sshd
```

Test new port from Windows:

```powershell
ssh -p 49222 -i $env:USERPROFILE\.ssh\ekar_vps_ed25519 -o IdentitiesOnly=yes ekardeploy@YOUR_VPS_IP
```

If it works, remove port 22 from the config:

```bash
nano /etc/ssh/sshd_config.d/99-hardening.conf
# remove: Port 22
```

Reload and remove UFW port 22 rule:

```bash
sshd -t
systemctl reload ssh

ufw delete allow 22/tcp
ufw status verbose
```

---

## 10) Fail2Ban for SSH

```bash
systemctl enable --now fail2ban
nano /etc/fail2ban/jail.d/sshd.local
```

Paste:

```ini
[sshd]
enabled = true
port = 49222
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
banaction = ufw
```

Restart and verify:

```bash
systemctl restart fail2ban
fail2ban-client status
fail2ban-client status sshd
```

---

## 11) Automatic security updates

```bash
sudo dpkg-reconfigure --priority=low unattended-upgrades
sudo cat /etc/apt/apt.conf.d/20auto-upgrades
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Recommended options:

```ini
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Remove-New-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:30";
```

Verify timers and test dry run:

```bash
systemctl list-timers --all | grep -E 'apt-daily|apt-daily-upgrade' || true
systemctl status apt-daily.timer apt-daily-upgrade.timer --no-pager
sudo unattended-upgrade --dry-run --debug
```

---

## 12) Kernel/network hardening (sysctl)

```bash
sudo nano /etc/sysctl.d/99-hardening.conf
```

Paste:

```ini
net.ipv4.ip_forward = 0
net.ipv6.conf.all.forwarding = 0

net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0

net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0

net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0
net.ipv6.conf.default.accept_source_route = 0

net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1

net.ipv4.tcp_syncookies = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
```

Apply and verify:

```bash
sudo sysctl --system
sysctl net.ipv4.ip_forward net.ipv4.conf.all.accept_redirects net.ipv4.tcp_syncookies
```

---

# Website Setup (Nginx + Node + App + DB)

## 13) Install Nginx and basic hardening

```bash
sudo apt -y install nginx
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
sudo ss -tulpn | grep -E 'nginx|:80|:443' || true
```

Hide nginx version:

```bash
sudo nano /etc/nginx/conf.d/00-hardening.conf
```

```ini
server_tokens off;
```

---

## 14) Security headers snippet (and how to apply it)

Create snippet:

```bash
sudo nano /etc/nginx/snippets/security-headers.conf
```

```ini
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

> We will add:  
> `include /etc/nginx/snippets/security-headers.conf;`  
> inside the HTTPS server blocks later.

---

## 15) Install GeoIP2 (DO THIS BEFORE adding `geoip2` to nginx config)

Edit the file
```bash
sudo nano /etc/apt/sources.list.d/debian.sources
```

Set Component to [main contrib]

```bash
sudo apt -y install libnginx-mod-http-geoip2 geoipupdate mmdb-bin
sudo nano /etc/GeoIP.conf
```

Example (use your MaxMind values):

```ini
AccountID YOUR_ACCOUNT_ID
LicenseKey YOUR_LICENSE_KEY
EditionIDs GeoLite2-Country GeoLite2-City
DatabaseDirectory /usr/share/GeoIP
```

Download databases:

```bash
sudo mkdir -p /usr/share/GeoIP
sudo geoipupdate -v
ls -lh /usr/share/GeoIP/GeoLite2-City.mmdb
mmdblookup --file /usr/share/GeoIP/GeoLite2-City.mmdb --ip 8.8.8.8 country iso_code
```

> **Do NOT** add `load_module ...` in site files. On Debian, the package handles module loading via `/etc/nginx/modules-enabled/`.

---

## 16) Node.js runtime + build tools

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install build-essential curl unzip
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt -y install nodejs
node -v && npm -v
```

> Note: `curl | bash` is common for NodeSource, but is a trust decision. Use only if you trust the source.

---

## 17) Create the app users + deployment directories

### 17.1) ekardeploy staging folder (WinSCP uploads here)

```bash
sudo mkdir -p /var/www/ekar_upload
sudo chown ekardeploy:ekardeploy /var/www/ekar_upload
sudo chmod 700 /var/www/ekar_upload
```

### 17.2) web user + live app directory

```bash
sudo mkdir -p /var/www/ekar
id web 2>/dev/null || sudo adduser --system --group --home /var/www/ekar web
sudo chown -R web:web /var/www/ekar
```

---

## 18) Upload your Next.js files (no git)

1) Use WinSCP to upload your app files to:
   - `/var/www/ekar_upload`

2) Move staging → live (forces correct ownership):

```bash
sudo rsync -a --delete --chown=web:web /var/www/ekar_upload/ /var/www/ekar/
```

Verify:

```bash
ls -ld /var/www/ekar /var/www/ekar_upload
id ekardeploy
id web
```

---

## 19) Environment variables (secrets) in /etc (recommended)

Create:

```bash
sudo mkdir -p /etc/ekar
sudo chown root:root /etc/ekar
sudo chmod 700 /etc/ekar

sudo nano /etc/ekar/ekar.env
```

Example (placeholders):

```bash
# App
NODE_ENV=production
PORT=3000

# Database (example)
DATABASE_URL=postgres://ekarapp:CHANGEME_PASSWORD@127.0.0.1:5432/ekar

# Add your app secrets here:
# JWT_SECRET=...
# NEXTAUTH_SECRET=...
# SMTP_PASSWORD=...
```

Lock file:

```bash
#sudo chown root:root /etc/ekar/ekar.env
#sudo chmod 600 /etc/ekar/ekar.env
#the below is needed for the service to access and read the file.
sudo chown root:web /etc/ekar/ekar.env
sudo chmod 640 /etc/ekar/ekar.env

sudo chown root:web /etc/ekar
sudo chmod 750 /etc/ekar

```

---

## 20) Build the app (as web, with env loaded)

```bash
#cd /var/www/ekar
#sudo -u web -H bash -c 'set -a; source /etc/ekar/ekar.env; set +a; npm ci && npm run build'

sudo systemd-run --unit=ekar-build --wait --collect \
  -p User=web -p Group=web \
  -p WorkingDirectory=/var/www/ekar \
  -p EnvironmentFile=/etc/ekar/ekar.env \
  /bin/bash -lc 'npm ci && npm run build'

```

---

## 21) Systemd service (Next.js) — runs as web

Create service:

```bash
sudo nano /etc/systemd/system/ekar.service
```

Paste:

```ini
[Unit]
Description=Ekar Next.js App
After=network.target
Wants=network.target

[Service]
Type=simple
WorkingDirectory=/var/www/ekar
User=web
Group=web

EnvironmentFile=/etc/ekar/ekar.env
Environment=NODE_ENV=production
Environment=PORT=3000
Environment=HOME=/var/www/ekar
Environment=PATH=/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin

ExecStart=/usr/bin/npm run start --silent

Restart=on-failure
RestartSec=3
TimeoutStopSec=15
KillSignal=SIGINT
SyslogIdentifier=ekar

NoNewPrivileges=true
PrivateTmp=true
ProtectHome=true
ReadWritePaths=/var/www/ekar

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ekar
sudo systemctl status ekar --no-pager
curl -I http://127.0.0.1:3000/
```

---

## 22) PostgreSQL setup (create role + database)

Install:

```bash
sudo apt -y install postgresql postgresql-contrib
sudo systemctl enable --now postgresql
sudo systemctl status postgresql --no-pager
```

Create DB + role:

```bash
sudo -i -u postgres psql
```

Inside `psql`:

```sql
CREATE ROLE ekarapp LOGIN PASSWORD 'CHANGEME_STRONG_PASSWORD';
CREATE DATABASE ekar OWNER ekarapp;
GRANT ALL PRIVILEGES ON DATABASE ekar TO ekarapp;
\q
```

Exit:

```bash
exit
```

> Update your `/etc/ekar/ekar.env` `DATABASE_URL` to match the real password.

### Initialize schema (run AFTER DB exists)

```bash
#cd /var/www/ekar
#PGPASSWORD='CHANGEME_STRONG_PASSWORD' psql -h 127.0.0.1 -U ekarapp -d ekar -f database_init/init.sql
sudo -u web -H bash -lc 'cd /var/www/ekar && psql -h 127.0.0.1 -U ekarapp -d ekar -f database_init/init.sql'

```

---

## 23) Provision initial app users (run AFTER DB init)

Run as `web` to avoid file permission issues:

```bash
#cd /var/www/ekar
#sudo -u web -H node scripts/provision-user.js --email you@example.com --role admin --password "CHANGEME"
sudo systemd-run --pty --wait --collect --unit=ekar-provision-$(date +%s) \
  -p User=web -p Group=web \
  -p WorkingDirectory=/var/www/ekar \
  -p EnvironmentFile=/etc/ekar/ekar.env \
  /bin/bash -lc 'node scripts/provision-user.js --email "****" --role **** --password "*****"'

```

Logs:

```bash
sudo journalctl -u ekar.service -e --no-pager
```

---

## 24) SSL certificates

### 24.1) Recommended: Certbot for admin subdomain

```bash
sudo apt -y install certbot python3-certbot-nginx
sudo certbot --nginx -d admin.ekarhomeimprovement.com --redirect -m you@example.com --agree-tos -n
systemctl status certbot.timer --no-pager
sudo certbot renew --dry-run
```

### 24.2) If using a manual cert/key for root domain

Copy:
- `ekarhomeimprovement.crt` → `/etc/ssl/certs/`
- `ekarhomeimprovement.key` → `/etc/ssl/private/`

Set permissions:

```bash
sudo chown root:root /etc/ssl/certs/ekarhomeimprovement.crt
sudo chown root:root /etc/ssl/private/ekarhomeimprovement.key
sudo chmod 644 /etc/ssl/certs/ekarhomeimprovement.crt
sudo chmod 600 /etc/ssl/private/ekarhomeimprovement.key
```

---

## 25) Nginx site config (HTTPS reverse proxy + GeoIP allow + admin mapping)

Create:

```bash
sudo nano /etc/nginx/sites-available/ekar
```

Paste (edit domains as needed):

```nginx
# ============================================================
# GeoIP2: Country allow (US)
# (GeoIP2 must be installed and .mmdb present before nginx -t)
# ============================================================
geoip2 /usr/share/GeoIP/GeoLite2-City.mmdb {
    $geoip2_country_code country iso_code;
}

# ============================================================
# Map for admin host: prefix upstream path with /admin
# while keeping the browser URL untouched.
# ============================================================
map $uri $admin_proxy_uri {
    default                                        /admin$uri;
    ~^/admin(?:/|$)                                $uri;

    ~^/_next/static/                               $uri;
    ~^/_next/image/                                $uri;
    ~^/_next/data/                                 $uri;
    ~^/images/                                     $uri;
    ~^/media/                                      $uri;
    ~^/(?:favicon\.ico|robots\.txt|sitemap\.xml|manifest\.json)$  $uri;
    ~^/api/                                        $uri;

    /                                              /admin;
}

# ============================================================
# HTTP -> HTTPS redirect
# ============================================================
server {
    listen 80;
    listen [::]:80;
    server_name ekarhomeimprovement.com www.ekarhomeimprovement.com admin.ekarhomeimprovement.com;

    return 301 https://$host$request_uri;
}

# ============================================================
# HTTPS: Main site (Next.js @ 127.0.0.1:3000)
# ============================================================
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name ekarhomeimprovement.com www.ekarhomeimprovement.com;

    include /etc/nginx/snippets/security-headers.conf;

    if ($geoip2_country_code != "US") { return 403; }
    error_page 403 =200 @geo_deny;

    ssl_certificate     /etc/ssl/certs/ekarhomeimprovement.crt;
    ssl_certificate_key /etc/ssl/private/ekarhomeimprovement.key;

    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;
    ssl_protocols TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    client_max_body_size 25m;

    location ^~ /admin { return 404; }

    location ^~ /media/ {
        alias /var/www/ekar/media/;
        try_files $uri =404;
        access_log off;
        expires 30d;
        add_header Cache-Control "public";
    }

    location ~* ^/images/(.*)$ {
        root /var/www/ekar/public;
        try_files /images/$1 =404;
        access_log off;
        expires 30d;
        add_header Cache-Control "public";
    }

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
# HTTPS: Admin subdomain (Next.js @ 127.0.0.1:3000)
# ============================================================
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name admin.ekarhomeimprovement.com;

    include /etc/nginx/snippets/security-headers.conf;

    if ($geoip2_country_code != "US") { return 403; }
    error_page 403 =200 @geo_deny;

    ssl_certificate /etc/letsencrypt/live/admin.ekarhomeimprovement.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/admin.ekarhomeimprovement.com/privkey.pem;

    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;
    ssl_protocols TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    client_max_body_size 25m;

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

        proxy_redirect ~^/admin$ /;
        proxy_redirect ~^/admin/(.*)$ /$1;
        proxy_redirect ~^https?://[^/]+/admin$ /;
        proxy_redirect ~^https?://[^/]+/admin/(.*)$ /$1;
    }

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

Enable site and reload:

```bash
sudo ln -sf /etc/nginx/sites-available/ekar /etc/nginx/sites-enabled/ekar
[ -f /etc/nginx/sites-enabled/default ] && sudo rm /etc/nginx/sites-enabled/default

sudo nginx -t
sudo systemctl reload nginx
```

---

## 26) Minimal permission model for Nginx static reads

Only needed if you use `alias /var/www/ekar/media` or read `/var/www/ekar/public/denied.html`.

```bash
sudo mkdir -p /var/www/ekar/public
sudo mkdir -p /var/www/ekar/media   # only if using /media/

sudo chown -R web:web /var/www/ekar

sudo chgrp -R www-data /var/www/ekar/public /var/www/ekar/media 2>/dev/null || true
sudo find /var/www/ekar/public /var/www/ekar/media -type d -exec chmod 750 {} \; 2>/dev/null || true
sudo find /var/www/ekar/public /var/www/ekar/media -type f -exec chmod 640 {} \; 2>/dev/null || true

sudo chmod 755 /var/www/ekar
sudo chmod 755 /var/www/ekar/public
sudo chmod 755 /var/www/ekar/public/images
```

Test denied page access:

```bash
sudo -u www-data test -r /var/www/ekar/public/denied.html && echo "OK" || echo "FAIL"
```

Create denied.html if missing:

```bash
echo "<h1>Access denied</h1>" | sudo tee /var/www/ekar/public/denied.html >/dev/null
sudo chown web:web /var/www/ekar/public/denied.html
sudo chgrp www-data /var/www/ekar/public/denied.html
sudo chmod 640 /var/www/ekar/public/denied.html
```

---

## 27) Deploy routine (WinSCP → rsync → build → restart)

1) Upload to `/var/www/ekar_upload` using WinSCP as `ekardeploy`
2) Then run:

```bash
sudo systemctl stop ekar

sudo rsync -a --delete --chown=web:web /var/www/ekar_upload/ /var/www/ekar/

cd /var/www/ekar
sudo -u web -H bash -c 'set -a; source /etc/ekar/ekar.env; set +a; npm ci && npm run build'

# If serving from /public or /media:
sudo chgrp -R www-data /var/www/ekar/public /var/www/ekar/media 2>/dev/null || true
sudo find /var/www/ekar/public /var/www/ekar/media -type d -exec chmod 750 {} \; 2>/dev/null || true
sudo find /var/www/ekar/public /var/www/ekar/media -type f -exec chmod 640 {} \; 2>/dev/null || true

sudo systemctl start ekar
sudo systemctl status ekar --no-pager

curl -I http://127.0.0.1:3000/
sudo nginx -t && sudo systemctl reload nginx
```

---

## 28) Quick troubleshooting

### App won’t start
```bash
sudo journalctl -u ekar -e --no-pager
```

### Nginx 403 for denied.html/images/media
```bash
sudo tail -n 100 /var/log/nginx/error.log
sudo -u www-data test -r /var/www/ekar/public/denied.html; echo $?
```

### npm permissions errors (EACCES)
```bash
sudo find /var/www/ekar -maxdepth 2 -not -user web -ls | head
sudo chown -R web:web /var/www/ekar
```

* * *
## 29) How to connect VS Code to `/var/www/ekar_upload` using the SSH key

> This uses the same `ekardeploy` SSH key setup from earlier and connects VS Code to the staging folder `/var/www/ekar_upload`. :contentReference[oaicite:0]{index=0}

### A) Prereqs (local PC)
1) Install **Visual Studio Code**
2) Install VS Code extension: **Remote - SSH** (by Microsoft)
3) Confirm you can SSH from your PC first (Windows example):

    ssh -p 49222 -i $env:USERPROFILE\.ssh\ekar_vps_ed25519 -o IdentitiesOnly=yes ekardeploy@YOUR_VPS_IP

> SSH runs on port **49222** in this setup, and the key file name shown is `ekar_vps_ed25519`. :contentReference[oaicite:1]{index=1}

### B) Add an SSH config entry (recommended)
Edit (or create) your SSH config:

- **Windows:** `C:\Users\<YOU>\.ssh\config`
- **Mac/Linux:** `~/.ssh/config`

Add:

    Host ekar-vps
      HostName YOUR_VPS_IP_OR_DOMAIN
      User ekardeploy
      Port 49222
      IdentityFile ~/.ssh/ekar_vps_ed25519
      IdentitiesOnly yes

> Keep the private key local (do not paste keys into the wiki or any repo). :contentReference[oaicite:2]{index=2}

### C) Connect from VS Code
1) Open VS Code  
2) Press `Ctrl+Shift+P` → run: **Remote-SSH: Connect to Host...**  
3) Pick: `ekar-vps`  
4) After it connects, go to **File → Open Folder** and open:

    /var/www/ekar_upload

That’s it — you’re now editing the same staging folder used for uploads. :contentReference[oaicite:3]{index=3}

### D) Common issues (quick fixes)
- **Permission denied (publickey)**  
  - Make sure you’re using the correct private key (`ekar_vps_ed25519`) and the correct port (`49222`). :contentReference[oaicite:4]{index=4}
- **VS Code can connect but you can’t open `/var/www/ekar_upload`**  
  - Confirm the folder exists and is owned by `ekardeploy`:

    ls -ld /var/www/ekar_upload

  - Expected: owned by `ekardeploy` with restrictive permissions. :contentReference[oaicite:5]{index=5}

# Connect pgAdmin to the `ekar` Postgres DB on the VPS (Secure) — SSH Tunnel

This guide lets you connect **pgAdmin on your laptop** to **Postgres on the VPS** **without opening port 5432 to the internet**.

✅ Recommended: **SSH tunnel**  
❌ Not recommended: opening Postgres `5432` publicly

---

## Prereqs

- SSH works to the VPS using your key
- SSH port is **49222**
- SSH user is **ekardeploy**
- Postgres is on the VPS (default port **5432**)
- DB name: **ekar**
- DB user (example): **ekarapp**

---

## Option A (Recommended): Use pgAdmin built-in SSH Tunnel

### 1) Create/Register a server in pgAdmin
In pgAdmin:
- Right-click **Servers** → **Register** → **Server…**

#### General tab
- Name: `ekar (VPS)`

#### Connection tab
- **Host name/address:** `127.0.0.1`
- **Port:** `5432`
- **Maintenance database:** `ekar`
- **Username:** `ekarapp`
- **Password:** *(your DB password)*

#### SSH Tunnel tab
- ✅ **Use SSH tunneling:** ON
- **Tunnel host:** `YOUR_VPS_IP_OR_DOMAIN`
- **Tunnel port:** `49222`
- **Username:** `ekardeploy`
- **Authentication:** `Identity file`
- **Identity file:** `C:\Users\<YOU>\.ssh\ekar_vps_ed25519` *(private key, not .pub)*
- **Passphrase:** *(only if your key has one)*

Click **Save** and connect.

---

## Option B: PowerShell SSH Tunnel + pgAdmin (Very reliable)

This option makes the tunnel in PowerShell first, then pgAdmin connects locally.

### 1) Start tunnel in PowerShell
Use a local port like **5433** to avoid conflicts:

```powershell
ssh -p 49222 -i $env:USERPROFILE\.ssh\ekar_vps_ed25519 -N -L 5433:127.0.0.1:5432 ekardeploy@YOUR_VPS_IP

