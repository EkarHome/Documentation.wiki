### System verification and updates:
* Show OS release details: confirm correct distro/version for proper hardening.
* Show kernel + architecture: ensures modern kernel and patched system after upgrades.
* Refresh APT package lists: required to reliably install latest security fixes.
* Full upgrade: closes known vulnerabilities; full-upgrade handles dependencies.
* Remove unused packages: reduces attack surface and removes leftover configs.
* Clean old cached packages: keeps system tidy, reduces errors, minor security benefit.

```bash
cat /etc/os-release
uname -a
apt update
apt -y full-upgrade
apt -y autoremove --purge
apt -y autoclean
reboot
```
### Timezone and time synchronization:
* Set timezone: correct timestamps matter for auditing, incident response, fail2ban bans, log correlation, and forensics.
* Verify time + NTP status: accurate time prevents messy logs and helps security tools work correctly; wrong time can break TLS validation and monitoring.
* Check time sync service: consistent time helps log integrity, alerting, certificate validation, and troubleshooting authentication/security issues.


```bash
sudo timedatectl set-timezone America/New_York
timedatectl
systemctl status systemd-timesyncd --no-pager
```
### Security & system tools installation (all in one command):
* sudo: allows least-privilege admin usage and audit trails via logs.
* curl & wget: fetch files from trusted sources; verify TLS/certs.
* ca-certificates: enables proper HTTPS/TLS verification.
* gnupg2: verify signed packages/repositories; prevents tampered installs.
* lsb-release: detects correct distro/version to avoid wrong commands.
* ufw: firewall to allow only required ports, block others.
* fail2ban: protects against brute-force attacks (e.g., SSH).
* unattended-upgrades: automatically applies security updates.
* apt-listchanges: shows important package updates and security changes.
* vim-tiny & nano: reliable editors for safe config changes.
* less: safely view long files/logs.
* htop: monitor processes and spot suspicious activity.
* iotop: detect abnormal disk writes (malware/ransomware).
* iftop: monitor network traffic, detect unexpected connections.
* iproute2: modern networking tools for routes, interfaces, sockets.
* dnsutils: verify DNS and troubleshoot domain resolution issues.
* lsof: check which process is using files/ports.
* psmisc: process management tools (pstree, killall, fuser).
* rsyslog: centralize and strengthen logging.
* logrotate: rotate logs to prevent disk exhaustion.
* openssh-server: remote administration; requires hardening post-install.

```bash
apt -y install sudo curl wget ca-certificates gnupg2 lsb-release ufw fail2ban \
unattended-upgrades apt-listchanges vim-tiny nano less htop iotop iftop iproute2 \
dnsutils lsof psmisc rsyslog logrotate openssh-server
```
### SSH service and exposure checks:
* Enable and start SSH: makes remote access reliable; ensure firewall rules and SSH hardening are applied to reduce attack exposure.
* Check SSH status: verify it’s running correctly and not failing due to config errors.
* List listening ports + owning processes: confirms what’s actually exposed to the network; aim for the smallest possible list (usually just SSH + web ports).

```bash
systemctl enable --now ssh
systemctl status ssh --no-pager
ss -tulpn
```

### Disable LLMNR / mDNS (remove port 5355 exposure)
* Create a full backup of /etc/systemd/resolved.conf before making changes.
> * The -a flag preserves permissions, ownership, and timestamps for safe restoration.
> * Appends today’s date (YYYY-MM-DD) so multiple backups can be kept.
* Open the config file in an editor to make persistent DNS resolver changes.
* Security note: editing directly works, but a drop-in file is usually cleaner/safer long-term.

```bash
cp -a /etc/systemd/resolved.conf /etc/systemd/resolved.conf.bak.$(date +%F)
nano /etc/systemd/resolved.conf
```
add/update these values in the file:

* This section defines settings for systemd-resolved’s resolver behavior.
* Disable LLMNR (Link-Local Multicast Name Resolution): reduces risk of local-network name spoofing/poisoning attacks.
* Disable Multicast DNS (mDNS / Bonjour style local discovery): reduces local discovery and spoofing surface; usually not needed on servers.

```ini
[Resolve]
LLMNR=no
MulticastDNS=no
```


* Restart the resolver service so the new configuration takes effect immediately.
> * Security-wise: ensures you’re actually running with the hardened settings.
* Show current service status and recent logs (without paging): confirms it restarted cleanly and helps catch configuration errors immediately.

```bash
systemctl restart systemd-resolved
systemctl status systemd-resolved --no-pager

```

### Monarx agent removal and verification:
* Stop the Monarx agent service immediately: halts its daemon and any active monitoring/network activity.
* Disable the Monarx agent from starting on boot: prevents persistence after reboot.
* Purge Monarx packages and configs: removes service configs, unit files, and package-owned settings.
* Remove unused dependencies installed only for Monarx: reduces attack surface.
* Clean old cached .deb packages: reduces clutter, minor security hygiene.
* Check for remaining Monarx processes: verifies the agent truly stopped.
* Inspect systemd unit status: confirms whether service is gone/disabled or if another supervisor manages it.
* Confirm no Monarx-related ports are listening: ensures no local/remote listeners remain.
* List extra APT repository files: third-party repos can reintroduce packages (supply-chain risk).
* Search APT sources for Monarx repo entries: ensures no repository is left behind.
* Remove Monarx repository file if it exists: prevents future package fetches.
* Refresh APT package index: ensures package lists reflect only trusted repositories.
* Confirm no Monarx packages remain installed: double-verifies complete removal.
* Double-check for running processes and listening ports: final validation step.
* List human users (UID >= 1000) excluding 'nobody': detect suspicious/unauthorized accounts.


```bash
systemctl stop monarx-agent
systemctl disable monarx-agent
apt -y purge monarx-agent monarx-protect monarx-protect-autodetect
apt -y autoremove --purge
apt -y autoclean
pgrep -a monarx || echo "OK: no monarx processes running"
systemctl status monarx-agent --no-pager
ss -tulpn | grep -E 'monarx|:1721|:65529' || echo "OK: no monarx ports are listening"
ls -al /etc/apt/sources.list.d/
grep -R "monarx" -n /etc/apt/sources.list /etc/apt/sources.list.d/* 2>/dev/null || echo "OK: no monarx apt entries found"
rm -f /etc/apt/sources.list.d/monarx.list
apt update
dpkg -l | grep -i monarx || echo "OK: no monarx packages installed"
pgrep -a monarx || echo "OK: no monarx processes running"
ss -tulpn | grep -Ei 'monarx|:1721|:65529' || echo "OK: no monarx ports listening"
awk -F: '($3>=1000)&&($1!="nobody"){print $1" uid="$3" home="$6" shell="$7}' /etc/passwd
```

### SSH
#### Non-root admin user creation and SSH directory setup:
* Confirm you are root on the VPS: avoids permission issues and prevents half-applied configuration changes.
* Create a dedicated non-root admin user and set a strong password: enforces least-privilege and reduces risk vs logging in as root.
* Add the user to the sudo group: allows administration without using root directly and provides audit logs.
* Verify group membership: confirms the user can administer before root login is disabled.
* Create the user's .ssh directory with proper permissions: ensures secure key storage for SSH.


```bash
whoami
adduser [uname]  
usermod -aG sudo [uname]
id [uname]
```
**On your laptop**
* Generate a modern Ed25519 keypair with stronger KDF rounds (-a 64) to protect the private key at rest.
> * Security: key-based auth is far more resistant to brute-force than passwords.
* Print the public key so you can copy it to the server.
> * Security: you ONLY share the .pub key—never the private key.
install -d -m 700 -o [uname]-g [uname]/home/[uname]/.ssh
```powershell
ssh-keygen -t ed25519 -a 64 -f $env:USERPROFILE\.ssh\[filename] -C "[uname]@ekar"
type $env:USERPROFILE\.ssh\[filename].pub
```
**On your vps**
* Ensures the .ssh directory exists so SSH recognizes the user's keys.
* Sets the correct permissions on the directory (700) to prevent other users from accessing it.
* Creates the authorized_keys file where allowed public keys are stored.
* Sets file permissions (600) to prevent tampering or disclosure; SSH requires secure permissions.
* Ensures the directory and file are owned by the correct user to prevent privilege confusion and SSH refusing the key.

```bash
install -d -m 700 -o $USERNAME -g $USERNAME /home/$USERNAME/.ssh
touch /home/$USERNAME/.ssh/authorized_keys
chmod 600 /home/$USERNAME/.ssh/authorized_keys
chown -R $USERNAME:$USERNAME /home/$USERNAME/.ssh
nano /home/$USERNAME/.ssh/authorized_keys
```
add the key generated on your laptop and save

* Re-apply ownership and permissions as a sanity check.
> Security: avoids “bad ownership or modes” errors and prevents accidentally open perms.
```bash
chown -R $USERNAME:$USERNAME /home/$USERNAME/.ssh
chmod 700 /home/$USERNAME/.ssh
chmod 600 /home/$USERNAME/.ssh/authorized_keys
```
* Remove old host key entry for the IP.
> Security: prevents connecting while your laptop still distrusts the server; use this after rebuild/reinstall.
* Test SSH login using your key.
> Security: ALWAYS confirm key login works in a NEW session before disabling password/root login.
```powershell
ssh-keygen -R $YOUR_VPS_IP
ssh -i $env:USERPROFILE\.ssh\KEY_NAME -o IdentitiesOnly=yes ADMIN_USER@YOUR_VPS_IP
```

* Backup the main sshd_config with a timestamp to allow fast rollback if you lock yourself out.
* Confirm that backups exist to verify safety before making changes.
* Use a drop-in configuration file instead of editing the main sshd_config: reduces conflicts with package updates and cloud-init defaults, and keeps changes modular.

```bash
cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%F_%H%M%S)
ls -al /etc/ssh/sshd_config*
nano /etc/ssh/sshd_config.d/99-hardening.conf
```
copy the contents below to the file and save

```ini
# =========================
# SSH Hardening (Debian 12)
# =========================

# Use SSH protocol 2 only (modern)
Protocol 2

# Only allow this specific user to SSH.
# Security: blocks all other accounts even if they exist or get created later.
AllowUsers ekardeploy

# Disable direct root login.
# Security: attackers commonly target root; forces least-privilege access.
PermitRootLogin no

# Enforce key-based auth only.
# Security: eliminates password brute-force and credential stuffing risk.
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
ChallengeResponseAuthentication no

# Limit brute-force and abuse.
# Security: reduces guessing attempts and resource exhaustion.
MaxAuthTries 3
LoginGraceTime 20
MaxSessions 5
MaxStartups 10:30:60

# Reduce attack surface.
# Security: disables features that are frequently abused or not needed on servers.
X11Forwarding no
AllowAgentForwarding no

# WARNING: This can break VS Code Remote-SSH and any port forwarding you use.
# Security: disabling forwarding reduces lateral movement/exfil routes.
AllowTcpForwarding no

PermitTunnel no
PermitUserEnvironment no

# Drop dead sessions.
# Security: reduces long-lived hijacked sessions and cleans up zombie connections.
ClientAliveInterval 300
ClientAliveCountMax 2

# More detailed logs.
# Security: better investigation/auditing (at the cost of slightly noisier logs).
LogLevel VERBOSE
```

Checking cloud-init’s SSH override file.
> Security: cloud-init can re-enable password auth; you MUST ensure it’s not undoing your hardening.

```bash
nano /etc/ssh/sshd_config.d/50-cloud-init.conf
```
Ensure password auth is disabled there too.
> Security: avoids cloud-init overriding your drop-in in some setups.

```ini
PasswordAuthentication no
```
* Search all SSH config files for any 'PasswordAuthentication' directives:
> ensures you know the effective source of truth and detect conflicts/duplicates.
* Configure cloud-init to disable SSH password authentication:
> prevents cloud-init from re-enabling password logins on reboot or provisioning events.

```bash
grep -Rni 'PasswordAuthentication' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf
nano /etc/cloud/cloud.cfg.d/99-disable-ssh-passwords.cfg
```
add/update the below in the file
```ini
ssh_pwauth: false
```

* Test the SSH configuration syntax before applying changes:
> prevents pushing a broken config that could lock you out.
* Expect 0 (success) from the test command.
* Reload SSH service (safer than restart):
> applies changes without killing existing SSH sessions.
* Confirm SSH is healthy and running.
* Show effective SSH settings:
> ensures you know the actual runtime configuration for root login, password auth, keyboard-interactive auth, and allowed users.

```bash
sshd -t
echo $?  # Expected output: 0 (success)
systemctl reload ssh
systemctl status ssh --no-pager
sshd -T | egrep -i 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|allowusers'

```
**On your laptop**

* Confirm that root login is blocked over SSH.
* Confirm that password authentication is blocked for the admin user.
* Confirm that key-based authentication works correctly for the created user.
> Using -i with IdentitiesOnly ensures the specific key is used and no other keys interfere.

```powershell
ssh root@YOUR_VPS_IP #should be blocked
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no USER@YOUR_VPS_IP #should be blocked
ssh -i $env:USERPROFILE\.ssh\KEY_NAME -o IdentitiesOnly=yes USER@YOUR_VPS_IP
```

### Configuring UFW

* Deny all incoming connections by default: reduces attack surface.
* Allow all outgoing connections by default: ensures the server can reach updates, APIs, and other services.
> Specific ports/services can be allowed later explicitly (e.g., SSH, HTTP, HTTPS).
* Allow SSH on temporary and new ports: ensures remote access while enforcing firewall rules.
* Allow HTTP (80/tcp) and HTTPS (443/tcp): required for web traffic.
* Using comments helps track purpose of each rule for auditing and clarity.
* Enabling the firewall enforces all configured rules, reducing the attack surface.
* Checking verbose status confirms which rules are active and ensures expected ports are allowed.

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
#### Change SSH port safely
* Backup the main sshd_config with a timestamp for quick rollback in case of mistakes.
* Use a drop-in configuration file instead of editing the main file:
> reduces conflicts with package updates and keeps changes modular.
* Editing manually allows you to apply hardening directives safely.

```bash
cp -a /etc/ssh/sshd_config /root/sshd_config.backup.$(date +%F_%H%M%S)
nano /etc/ssh/sshd_config.d/99-hardening.conf
```
Add/update the below
```ini
# TEMP: listen on both ports until we verify new port works
Port 22
Port 49222

Protocol 2

# Disable root SSH login (we keep your current root session open while testing)
PermitRootLogin no

# Keys only (after your key test succeeds)
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
ChallengeResponseAuthentication no

UsePAM yes

X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding local
PermitTunnel no

MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2

```

Test SSH configuration syntax to prevent misconfigurations that could lock you out.
* Check the exit code (0 = success) to confirm the syntax is valid.
* Reload SSH service to apply changes without disconnecting active sessions.
* Verify SSH daemon is listening on the expected ports.
* Test key-based login on the new SSH port to ensure remote access works as intended.

```bash
sshd -t
echo $?  # Expected output: 0 (success)
systemctl reload ssh
ss -tulpn | grep sshd
ssh -p 49222 -i $env:USERPROFILE\.ssh\ekar_vps_ed25519 debian@<YOUR_VPS_IP>
```

If the new port works, remove port 22.
 
```bash
nano /etc/ssh/sshd_config.d/99-hardening.conf
```
remove port 22 and save 

```ini
Port 22
```

check ssh syntax and reload

```bash
sshd -t
systemctl reload ssh
```
remove firewall allow for 22

```bash
ufw delete allow 22/tcp
ufw status verbose
```

### Fail2ban for SSH

Enable fail2ban and Create an sshd jail override

```bash
systemctl enable --now fail2ban
nano /etc/fail2ban/jail.d/sshd.local
```

copy the contents below to the file and save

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

reload fail2ban

```bash
systemctl restart fail2ban
fail2ban-client status
fail2ban-client status sshd
```

### Automatic security updates

Enable auto-upgrades
```bash
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

Confirm the “auto-upgrades” config file exists and is enabled
```bash
sudo cat /etc/apt/apt.conf.d/20auto-upgrades
```
Make sure it only installs what we want

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Optional (recommended): enable automatic removal of unused deps
Optional (cautious): auto-reboot if required
```ini
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Remove-New-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:30";
```
Verify systemd timers that run apt jobs
```bash
systemctl list-timers --all | grep -E 'apt-daily|apt-daily-upgrade' || true
systemctl status apt-daily.timer apt-daily-upgrade.timer --no-pager
```
Dry-run a security update (no changes, just verification)
```bash
sudo unattended-upgrade --dry-run --debug
```
### Baseline kernel/network hardening

```bash
sudo nano /etc/sysctl.d/99-hardening.conf
```

```ini
# ---- Basic network hardening (safe defaults for servers) ----
net.ipv4.ip_forward = 0
net.ipv6.conf.all.forwarding = 0

# Disable ICMP redirects and source routing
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

# Log suspicious packets
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1

# Enable SYN cookies (basic DoS resilience)
net.ipv4.tcp_syncookies = 1

# Ignore broadcast pings
net.ipv4.icmp_echo_ignore_broadcasts = 1

```

Apply sysctl changes immediately

```bash
sudo sysctl --system
```

Confirm a few key values took effect

```bash
sysctl net.ipv4.ip_forward net.ipv4.conf.all.accept_redirects net.ipv4.tcp_syncookies
```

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