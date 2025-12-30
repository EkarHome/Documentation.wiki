# System verification and updates:

```bash
cat /etc/os-release   # Shows OS version to ensure correct security updates and hardening steps
uname -a              # Displays kernel info to verify version and check for security patch needs
apt update            # Updates package lists so the system can install the latest security fixes
apt -y full-upgrade   # Installs all updates, patching vulnerabilities including kernel updates
apt -y autoremove --purge  # Removes unused packages to reduce attack surface and leftover configs
apt -y autoclean      # Deletes cached packages to prevent use of outdated or vulnerable files
reboot                # Reboots system to activate kernel and critical security updates

```
# Timezone and time synchronization:

```bash
sudo timedatectl set-timezone America/New_York  # Sets correct timezone for accurate logs and security event correlation
timedatectl                                   # Verifies system time and timezone for reliable auditing
systemctl status systemd-timesyncd --no-pager  # Confirms time sync service is active to prevent time-based attacks
```
# Security & system tools installation:

```bash
apt -y install sudo                 # Enables controlled privilege escalation instead of root login
apt -y install curl                 # Secure data transfers for fetching updates and security tools
apt -y install wget                 # Reliable file downloads from trusted sources
apt -y install ca-certificates      # Ensures TLS certificates are trusted for secure connections
apt -y install gnupg2               # Verifies package signatures to prevent tampered installs
apt -y install lsb-release          # Identifies OS version for compatibility and secure repos
apt -y install ufw                  # Simplifies firewall management to restrict network access
apt -y install fail2ban             # Blocks brute-force attacks by banning abusive IPs
apt -y install unattended-upgrades  # Automatically applies critical security updates
apt -y install apt-listchanges      # Alerts on important changes during package upgrades
apt -y install vim-tiny              # Secure CLI text editor for system configuration
apt -y install nano                 # Simple editor for safely editing config files
apt -y install less                 # Safely views logs without modifying files
apt -y install htop                 # Monitors processes to detect suspicious activity
apt -y install iotop                # Tracks disk I/O to spot abnormal behavior
apt -y install iftop                # Monitors network traffic for unexpected connections
apt -y install iproute2             # Manages networking securely and replaces legacy tools
apt -y install dnsutils             # Diagnoses DNS issues and detects hijacking
apt -y install lsof                 # Lists open files to identify hidden or malicious processes
apt -y install psmisc               # Manages processes to investigate suspicious services
apt -y install rsyslog              # Centralizes logging for auditing and incident response
apt -y install logrotate            # Prevents log overflow and preserves audit history
apt -y install openssh-server       # Enables secure remote access using encrypted SSH

```
# SSH service and exposure checks:

```bash
systemctl enable --now ssh      # Enables and starts SSH for secure, encrypted remote access
systemctl status ssh --no-pager # Verifies SSH service is running and not in an error state
ss -tulpn                      # Lists listening ports to detect unexpected or exposed services
```

# Disable LLMNR / mDNS (remove port 5355 exposure)

```bash
cp -a /etc/systemd/resolved.conf /etc/systemd/resolved.conf.bak.$(date +%F)  # Backs up config to allow safe rollback after changes
nano /etc/systemd/resolved.conf                                             # Edits DNS config to harden name resolution and prevent leaks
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


# Non-root admin user creation and SSH directory setup:

```bash
EUSER=[add new user here]   # Defines a non-root user to reduce direct root access
whoami                     # Confirms current user to avoid unsafe account changes
adduser $EUSER             # Creates a new user for safer, auditable system access
usermod -aG sudo $EUSER    # Grants admin rights while keeping root login restricted
id $EUSER                  # Verifies user groups to confirm correct privilege assignment
```

# On Windows: Generate a Secure SSH Key Pair (Ed25519)

```powershell
ssh-keygen -t ed25519 -a 64 -f $env:USERPROFILE\.ssh\[filename] -C "[uname]@ekar"  # Creates a strong SSH key to replace passwords
type $env:USERPROFILE\.ssh\[filename].pub                                       # Displays public key for safe server authorization
```

# Secure SSH Access for the New User

```bash
install -d -m 700 -o $EUSER -g $EUSER /home/$EUSER/.ssh  # Creates secure SSH directory with strict permissions
touch /home/$EUSER/.ssh/authorized_keys                 # Creates file to store allowed public SSH keys
chown -R $EUSER:$EUSER /home/$EUSER/.ssh                # Ensures correct ownership to avoid SSH permission errors
chmod 700 /home/$EUSER/.ssh                             # Ensures only the user can access .ssh to prevent unauthorized access
chmod 600 /home/$EUSER/.ssh/authorized_keys             # Restricts key file access to prevent unauthorized reading
nano /home/$EUSER/.ssh/authorized_keys                  # Adds public keys to enable key-based SSH login
```
**add the key generated on your laptop and save**

Re-apply ownership and permissions as a sanity check.

```bash
chown -R $EUSER:$EUSER /home/$EUSER/.ssh                # Ensures correct ownership to avoid SSH permission errors
chmod 700 /home/$EUSER/.ssh                             # Ensures only the user can access .ssh to prevent unauthorized access
chmod 600 /home/$EUSER/.ssh/authorized_keys             # Restricts key file access to prevent unauthorized reading
```
## Test SSH login using your key.
```powershell
ssh -i $env:USERPROFILE\.ssh\KEY_NAME -o IdentitiesOnly=yes ADMIN_USER@YOUR_VPS_IP  # Securely connects using a specific SSH key, ignoring other keys
```
# Backup and Harden SSH Configuration

```bash
cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%F_%H%M%S)  # Backup SSH config before changes for safe rollback
ls -al /etc/ssh/sshd_config*                                             # Lists SSH config files to verify backups exist
nano /etc/ssh/sshd_config.d/99-hardening.conf                             # Edits SSH hardening settings (disable root login, enforce keys, etc.)
```

**copy the contents below to the file and save**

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

# Review Cloud-Init SSH Configuration

```bash
nano /etc/ssh/sshd_config.d/50-cloud-init.conf  # Edits default cloud-init SSH settings to ensure secure defaults
```

```ini
PasswordAuthentication no
```

# Disable SSH Password Authentication
```bash
grep -Rni 'PasswordAuthentication' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf  # Finds any password login settings
nano /etc/cloud/cloud.cfg.d/99-disable-ssh-passwords.cfg                               # Configures cloud-init to disable SSH password login
```
```ini
ssh_pwauth: false
```

# Test and Apply SSH Hardening

```bash
sshd -t                                               # Checks SSH config syntax for errors before applying changes
echo $?                                               # Confirms previous test succeeded (0 = no errors)
systemctl reload ssh                                  # Reloads SSH service to apply new hardening settings
systemctl status ssh --no-pager                       # Verifies SSH is active and running after changes
sshd -T | egrep -i 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|allowusers'  # Shows key SSH hardening settings to confirm security


```
# On Laptop:  Verify SSH Access Restrictions

```powershell
ssh root@85.209.95.66                                           # Tests that root login is blocked (should fail)
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no USER@85.209.95.66 # Tests password-only login (should fail)
ssh -i $env:USERPROFILE\.ssh\KEY_NAME -o IdentitiesOnly=yes USER@85.209.95.66  # Tests key-based login for the new user (should succeed)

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
# Website Setup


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

copy certs /etc/ssl/certs/ 
copy keys /etc/ssl/private/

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
sudo certbot --nginx -d admin.ekarhomeimprovement.com --redirect -m [email](mailto:email) --agree-tos -n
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
node scripts/provision-user.js --email [***](mailto:***) --role *** --password "***"
sudo journalctl -u ekar.service -e -f
node scripts/provision-user.js --email [a@b.com](mailto:a@b.com) --role *** --password "***"
psql -U web -d ekar -f database_init/init.sql
```
