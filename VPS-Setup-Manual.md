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
# Test SSH login using your key.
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
# On Windows:  Verify SSH Access Restrictions

```powershell
ssh root@85.209.95.66                                           # Tests that root login is blocked (should fail)
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no USER@85.209.95.66 # Tests password-only login (should fail)
ssh -i $env:USERPROFILE\.ssh\KEY_NAME -o IdentitiesOnly=yes USER@85.209.95.66  # Tests key-based login for the new user (should succeed)

```

# Configure Basic Firewall Rules with UFW

```bash
ufw default deny incoming                     # Blocks all incoming traffic by default for security
ufw default allow outgoing                     # Allows all outgoing traffic from the VPS
ufw allow 22/tcp comment 'SSH temporary'      # Temporarily allows SSH on port 22 for initial access
ufw allow 49222/tcp comment 'SSH new port'    # Opens your preferred SSH port for secure remote access
ufw allow 80/tcp comment 'HTTP'               # Allows web traffic on port 80
ufw allow 443/tcp comment 'HTTPS'             # Allows secure web traffic on port 443
ufw enable                                     # Activates UFW with the configured rules
ufw status verbose                             # Shows detailed status of active firewall rules
```
# Change SSH port safely

```bash
cp -a /etc/ssh/sshd_config /root/sshd_config.backup.$(date +%F_%H%M%S)  # Backup current SSH config before hardening
nano /etc/ssh/sshd_config.d/99-hardening.conf                             # Edit SSH hardening settings (disable root, enforce keys, etc.)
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

# Test and Apply SSH Hardening Changes

```bash
sshd -t                                               # Check SSH config syntax for errors
echo $?                                               # Confirms test result (0 = no errors)
systemctl reload ssh                                  # Reload SSH service to apply new config
ss -tulpn | grep sshd                                 # Verifies SSH service is listening on the expected port
ssh -p 49222 -i $env:USERPROFILE\.ssh\ekar_vps_ed25519 debian@<YOUR_VPS_IP>  # Tests key-based login on new SSH port
```

If the new port works, remove port 22.
 
```bash
nano /etc/ssh/sshd_config.d/99-hardening.conf
```
remove port 22 and save 

```ini
Port 22 #Remove this line
```

# Validate and Reload SSH Configuration

```bash
sshd -t                       # Tests SSH config syntax for errors before applying changes
systemctl reload ssh           # Reloads SSH service to apply any validated configuration updates
```
# Remove Temporary SSH Rule for Port 22 and Verify Firewall

```bash
ufw delete allow 22/tcp       # Removes temporary SSH access on port 22 after switching to new port
ufw status verbose            # Displays detailed status of current firewall rules to confirm changes

```

# Enable and Configure Fail2Ban for SSH

```bash
systemctl enable --now fail2ban         # Starts and enables Fail2Ban to block repeated failed login attempts
nano /etc/fail2ban/jail.d/sshd.local   # Edit SSH jail to configure ban rules, max retries, and ignore trusted IPs
```

```ini
[sshd]                  # SSH-specific jail configuration
enabled = true           # Activates this jail
port = 49222             # Monitored SSH port
backend = systemd         # Uses systemd journal for log monitoring
maxretry = 5             # Blocks IP after 5 failed attempts
findtime = 10m           # Time window to count failed attempts
bantime = 1h             # Duration of IP ban
banaction = ufw          # Uses UFW to block offending IPs

```

# Restart and Verify Fail2Ban

```bash
systemctl restart fail2ban         # Restarts Fail2Ban to apply new SSH jail configuration
fail2ban-client status             # Shows overall Fail2Ban status and active jails
fail2ban-client status sshd        # Displays detailed status of the SSH jail, including banned IPs
```

# Configure Automatic Security Updates

```bash
sudo dpkg-reconfigure --priority=low unattended-upgrades  # Enables automatic installation of security updates for the VPS
sudo cat /etc/apt/apt.conf.d/20auto-upgrades  # Displays auto-update settings to ensure security updates are enabled
```

# Edit Unattended-Upgrades Configuration

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades  # Configure which packages receive automatic security updates
```

Optional (recommended): enable automatic removal of unused deps
Optional (cautious): auto-reboot if required
```ini
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Remove-New-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "04:30";
```
# Verify Automatic Update Timers
```bash
systemctl list-timers --all | grep -E 'apt-daily|apt-daily-upgrade' || true  # Lists all scheduled APT update timers to confirm automatic updates
systemctl status apt-daily.timer apt-daily-upgrade.timer --no-pager   # Shows detailed status of APT daily update and upgrade timers
```
# Test Unattended-Upgrades (Dry Run)
```bash
sudo unattended-upgrade --dry-run --debug  # Simulates automatic upgrades and shows detailed debug info without applying changes
```
# Configure Kernel Hardening with sysctl

```bash
sudo nano /etc/sysctl.d/99-hardening.conf  # Edit kernel parameters to improve network and system security
```

```ini
# ---- Basic network hardening (safe defaults for servers) ----
# Disable IPv4 packet forwarding to prevent the server from acting as a router
net.ipv4.ip_forward = 0
# Disable IPv6 packet forwarding to prevent the server from routing IPv6 packets
net.ipv6.conf.all.forwarding = 0
# Do not accept ICMP redirects on all IPv4 interfaces
net.ipv4.conf.all.accept_redirects = 0
# Do not accept ICMP redirects on default IPv4 interface
net.ipv4.conf.default.accept_redirects = 0
# Do not accept ICMP redirects on all IPv6 interfaces
net.ipv6.conf.all.accept_redirects = 0
# Do not accept ICMP redirects on default IPv6 interface
net.ipv6.conf.default.accept_redirects = 0
# Do not send ICMP redirects on all IPv4 interfaces
net.ipv4.conf.all.send_redirects = 0
# Do not send ICMP redirects on default IPv4 interface
net.ipv4.conf.default.send_redirects = 0
# Do not accept source-routed packets on all IPv4 interfaces
net.ipv4.conf.all.accept_source_route = 0
# Do not accept source-routed packets on default IPv4 interface
net.ipv4.conf.default.accept_source_route = 0
# Do not accept source-routed packets on all IPv6 interfaces
net.ipv6.conf.all.accept_source_route = 0
# Do not accept source-routed packets on default IPv6 interface
net.ipv6.conf.default.accept_source_route = 0
# Log packets with impossible addresses ("martians") on all IPv4 interfaces
net.ipv4.conf.all.log_martians = 1
# Log packets with impossible addresses ("martians") on default IPv4 interface
net.ipv4.conf.default.log_martians = 1
# Enable TCP SYN cookies to protect against SYN flood attacks
net.ipv4.tcp_syncookies = 1
# Ignore broadcast ICMP echo requests to prevent smurf attacks
net.ipv4.icmp_echo_ignore_broadcasts = 1

```

# Apply All sysctl Configurations

```bash
sudo sysctl --system  # Loads and applies all sysctl settings from /etc/sysctl.d/ and related files
```

# Verify Key sysctl Network Settings

```bash
sysctl net.ipv4.ip_forward net.ipv4.conf.all.accept_redirects net.ipv4.tcp_syncookies  # Displays current values of important network hardening settings to confirm they are applied
```
# Website Setup


# Install and Harden Nginx Web Server

```bash
sudo apt -y install nginx                                  # Installs Nginx web server for hosting sites
sudo systemctl enable --now nginx                          # Starts Nginx and enables it to run on boot
sudo systemctl status nginx --no-pager                     # Verifies Nginx is active and running
sudo ss -tulpn | grep -E 'nginx|:80|:443' || true         # Confirms Nginx is listening on HTTP/HTTPS ports
sudo nano /etc/nginx/conf.d/00-hardening.conf              # Edit Nginx hardening config (security headers, TLS, limits)
```

```ini
# Hides Nginx version in HTTP headers to reduce information disclosure
server_tokens off;
```
# Configure Nginx Security Headers

```bash
sudo nano /etc/nginx/snippets/security-headers.conf  # Create/edit security headers snippet to improve HTTP security
```

```ini
# Prevent browsers from MIME-sniffing the content
add_header X-Content-Type-Options "nosniff" always;
# Prevent the site from being framed to avoid clickjacking
add_header X-Frame-Options "SAMEORIGIN" always;
# Control referrer information sent to other sites
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
# Restrict access to browser features like camera, microphone, geolocation
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

# Prepare VPS for Node.js Web Application

```bash
sudo mkdir -p /var/www/ekar                       # Create application directory for the Node.js app
apt update && apt upgrade -y                       # Update package lists and upgrade all packages
apt install -y git build-essential curl unzip     # Install tools needed for building and managing apps
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -  # Add Node.js 22.x repository
sudo apt install -y nodejs                         # Install Node.js runtime
node -v && npm -v                                  # Verify Node.js and npm installation
id web 2>/dev/null || adduser --system --group --home /var/www/ekar web  # Create a dedicated system user 'web' for running the app
chown -R web:web /var/www/ekar                     # Set ownership of app directory to 'web' user
sudo -u web rm -rf /var/www/ekar/.next             # Remove any existing build directory safely as 'web' user
chmod -R u+rwX /var/www/ekar                       # Set correct permissions for app directory (user read/write/execute)
```

# copy ekar files to /var/www/ekar


# Build Node.js App and Configure Systemd Service

```bash
sudo -u web -H npm ci                   # Install exact dependencies from package-lock.json as 'web' user
sudo -u web -H npm run build            # Build the Node.js application as 'web' user
nano /etc/systemd/system/ekar.service   # Create systemd service to manage the Node.js app automatically
```

```ini
[Unit]
Description=Ekar Next.js App                 # Service description
After=network.target                         # Start after network is available
Wants=network.target

[Service]
Type=simple                                  # Simple service type for Node.js app
WorkingDirectory=/var/www/ekar               # Directory where the app runs
User=web                                     # Run as dedicated 'web' user
Group=web                                    # Run as 'web' group
EnvironmentFile=/etc/ekar/ekar.env           # Load all secrets here (NOT in /var/www/ekar)
Environment=NODE_ENV=production              # Set production environment
Environment=PORT=3000                        # Define app port
Environment=HOME=/var/www/ekar
Environment=PATH=/usr/bin:/bin               # Ensure proper PATH for binaries

ExecStart=/usr/bin/npm run start --silent    # Command to start the app
Restart=on-failure                           # Restart on crash
RestartSec=3                                 # Wait 3 seconds before restarting
KillSignal=SIGINT                             # Gracefully stop the app
TimeoutStopSec=10                            # Timeout for stopping service
SyslogIdentifier=ekar                        # Logs identifier in syslog

# --- Minimal safe hardening (won't break most Next.js apps) ---
NoNewPrivileges=true
PrivateTmp=true
ProtectHome=true

# Allow writes only where the app should write
ReadWritePaths=/var/www/ekar

[Install]
WantedBy=multi-user.target                   # Enable service to start at boot

```

# Enable and Verify Node.js App Service
```bash
systemctl daemon-reload              # Reload systemd to recognize the new ekar.service
systemctl enable --now ekar          # Enable and start the ekar service immediately
systemctl status ekar --no-pager     # Verify the ekar service is running without paging output
curl -I http://127.0.0.1:3000/      # Check HTTP headers from the local Node.js app to confirm it's serving
```

# Place SSL/TLS Certificates and Keys
* copy .crt /etc/ssl/certs/ 
* copy .key /etc/ssl/private/

# Secure SSL/TLS Files and Configure Nginx Site
```bash
chown root:root /etc/ssl/certs/ekarhomeimprovement.crt       # Set certificate ownership to root for security
chown root:root /etc/ssl/private/ekarhomeimprovement.key    # Set private key ownership to root to restrict access
chmod 644 /etc/ssl/certs/ekarhomeimprovement.crt            # Readable by all, writable only by root
chmod 600 /etc/ssl/private/ekarhomeimprovement.key          # Read/write only by root to protect key
nano /etc/nginx/sites-available/ekar                        # Edit Nginx site config to enable SSL and link cert/key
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

# Nginx Site Setup

```bash
ln -sf /etc/nginx/sites-available/ekar /etc/nginx/sites-enabled/ekar # Enable ekar site by linking it to sites-enabled
[ -f /etc/nginx/sites-enabled/default ] && rm /etc/nginx/sites-enabled/default  # Remove default Nginx site to avoid conflicts

```

# PostgreSQL Setup

```bash
sudo apt install -y postgresql postgresql-contrib          # Install PostgreSQL server and contrib modules
sudo -i -u postgres # Switch to the postgres system user
psql # Open the PostgreSQL interactive shell
# Inside the psql shell, run the password commands
ALTER USER postgres WITH PASSWORD '*****';
ALTER USER web WITH PASSWORD '*****';
\q # Exit the psql shell
exit # Exit back to your normal user
```
# SSL Certificate Setup (for admin site)

```bash
sudo apt install -y certbot python3-certbot-nginx         # Install Certbot for Nginx SSL management
sudo certbot --nginx -d admin.ekarhomeimprovement.com --redirect -m [email](mailto:email) --agree-tos -n  # Automatically request and install SSL certificate with redirect
systemctl status certbot.timer                             # Verify Certbot auto-renewal timer is active
sudo certbot renew --dry-run                               # Test automatic renewal without making changes
```

# Nginx GeoIP Setup
```bash
sudo apt install -y libnginx-mod-http-geoip2 geoipupdate mmdb-bin  

sudo nano /etc/GeoIP.conf
```

```ini
# Please see https://dev.maxmind.com/geoip/updating-databases?lang=en for
# instructions on setting up geoipupdate, including information on how to
# download a pre-filled GeoIP.conf file.

# Replace YOUR_ACCOUNT_ID_HERE and YOUR_LICENSE_KEY_HERE with an active account
# ID and license key combination associated with your MaxMind account. These
# are available from https://www.maxmind.com/en/my_license_key.
# AccountID YOUR_ACCOUNT_ID_HERE
# LicenseKey YOUR_LICENSE_KEY_HERE

# Enter the edition IDs of the databases you would like to update.
# Multiple edition IDs are separated by spaces.
#
# Include one or more of the following edition IDs:
# * GeoLite2-ASN - GeoLite 2 ASN
# * GeoLite2-City - GeoLite 2 City
# * GeoLite2-Country - GeoLite2 Country
AccountID *******
LicenseKey *******
EditionIDs GeoLite2-Country GeoLite2-City 
DatabaseDirectory /usr/share/GeoIP
```

```bash
sudo mkdir -p /usr/share/GeoIP                             # Create directory for GeoIP databases
sudo geoipupdate -v                                        # Download latest GeoIP databases
ls -lh /usr/share/GeoIP/GeoLite2-City.mmdb                # Verify GeoIP database file exists
mmdblookup --file /usr/share/GeoIP/GeoLite2-City.mmdb --ip 8.8.8.8 country iso_code  
# Test GeoIP database lookup
grep -R "geoip2_module" /etc/nginx/modules-enabled /etc/nginx/nginx.conf || true  
# Check if GeoIP2 module is already loaded
load_module modules/ngx_http_geoip2_module.so; # Load GeoIP2 Nginx module
```

# Node.js App User Provisioning

```bash
cd /var/www/ekar                                         # Navigate to app directory
node scripts/provision-user.js --email [***](mailto:***) --role *** --password "***"  
# Provision initial user via script

sudo journalctl -u ekar.service -e -f                    # View live logs of the Node.js service
node scripts/provision-user.js --email [a@b.com](mailto:a@b.com) --role *** --password "***"  
# Provision additional user if needed
```

# Database Initialization

```bash
psql -U web -d ekar -f database_init/init.sql           # Initialize app database with schema and seed data
```

# Setting up ekardeploy

```bash
sudo mkdir -p /var/www/ekar_upload
sudo chown ekardeploy:ekardeploy /var/www/ekar_upload
sudo chmod 700 /var/www/ekar_upload
```

# Setting up web

```bash
sudo mkdir -p /var/www/ekar # Create app folder if it doesn't exist
id web 2>/dev/null || sudo adduser --system --group --home /var/www/ekar web # Create web user if not already created
sudo chown -R web:web /var/www/ekar # Give ownership to web (important for service + builds)
```

# Deploy move (staging → live) without breaking permissions

```bash
sudo rsync -a --delete --chown=web:web /var/www/ekar_upload/ /var/www/ekar/
```

# Quick verification (make sure this piece is correct)

```bash
ls -ld /var/www/ekar /var/www/ekar_upload
id ekardeploy
id web
```

# Minimal permission model (recommended)

```bash
# Ensure folders exist
sudo mkdir -p /var/www/ekar/public
sudo mkdir -p /var/www/ekar/media   # only if you use /media alias

# Keep entire app owned by web
sudo chown -R web:web /var/www/ekar

# Give nginx read-only to public + media
sudo chgrp -R www-data /var/www/ekar/public /var/www/ekar/media 2>/dev/null || true
sudo find /var/www/ekar/public /var/www/ekar/media -type d -exec chmod 750 {} \; 2>/dev/null || true
sudo find /var/www/ekar/public /var/www/ekar/media -type f -exec chmod 640 {} \; 2>/dev/null || true
```

#  Quick tests (to confirm you won’t get 403 from static reads)
```bash
sudo -u www-data test -r /var/www/ekar/public/denied.html && echo "OK: nginx can read denied.html" || echo "FAIL: denied.html not readable"
```
if denied.html doesn't exist create it now

```bash
echo "<h1>Access denied</h1>" | sudo tee /var/www/ekar/public/denied.html >/dev/null
sudo chown web:web /var/www/ekar/public/denied.html
sudo chgrp www-data /var/www/ekar/public/denied.html
sudo chmod 640 /var/www/ekar/public/denied.html
```

# Test media folder (only if you use /media/ alias)
```bash
sudo -u www-data test -x /var/www/ekar/media && echo "OK: nginx can traverse media/" || echo "FAIL: media/ not accessible"
```

# Confirm the service is running as web

```bash
systemctl cat ekar
systemctl show -p User -p Group -p WorkingDirectory -p ExecStart ekar
```
you should see:

* User=web
* Group=web
* WorkingDirectory=/var/www/ekar

# Minimum permissions required for the service to work
Run these checks:
```bash
sudo -u web test -w /var/www/ekar && echo "OK: web can write /var/www/ekar" || echo "FAIL"
sudo -u web test -w /var/www/ekar/.next 2>/dev/null && echo "OK: web can write .next" || echo "NOTE: .next doesn't exist yet"
sudo -u web test -w /var/www/ekar/node_modules 2>/dev/null && echo "OK: web can write node_modules" || echo "NOTE: node_modules doesn't exist yet"
```

fix if any fail

```bash
sudo chown -R web:web /var/www/ekar
```

# Environment variables (least confusing way)
Put secrets in: /etc/ekar/ekar.env (root-owned)

```bash
sudo mkdir -p /etc/ekar
sudo chown root:root /etc/ekar
sudo chmod 700 /etc/ekar
sudo nano /etc/ekar/ekar.env
```
add the contents and lock it

```bash
sudo chown root:root /etc/ekar/ekar.env
sudo chmod 600 /etc/ekar/ekar.env
sudo systemctl edit --full ekar

```

If your build requires env vars

```bash
cd /var/www/ekar
sudo -u web -H bash -c 'set -a; source /etc/ekar/ekar.env; set +a; npm ci && npm run build'
```

# Deploy using winscp

```bash
sudo systemctl stop ekar #Stop the service (recommended)
sudo rsync -a --delete --chown=web:web /var/www/ekar_upload/ /var/www/ekar/ #Copy staging to live AND force correct ownership
# Build as web (with env loaded)
cd /var/www/ekar
sudo -u web -H bash -c 'set -a; source /etc/ekar/ekar.env; set +a; npm ci && npm run build'
#Re-apply Nginx read perms for static folders
sudo chgrp -R www-data /var/www/ekar/public /var/www/ekar/media 2>/dev/null || true
sudo find /var/www/ekar/public /var/www/ekar/media -type d -exec chmod 750 {} \; 2>/dev/null || true
sudo find /var/www/ekar/public /var/www/ekar/media -type f -exec chmod 640 {} \; 2>/dev/null || true
#Start service again
sudo systemctl start ekar
sudo systemctl status ekar --no-pager
#Quick health checks
curl -I http://127.0.0.1:3000/
sudo nginx -t && sudo systemctl reload nginx

```


```bash
ls -ld /var/www/ekar_upload
#Should show owner ekardeploy.

```

if not

```bash
sudo chown ekardeploy:ekardeploy /var/www/ekar_upload
sudo chmod 700 /var/www/ekar_upload
```

```bash
ls -ld /var/www/ekar
#Should show owner web.
```

if not

```bash
sudo chown -R web:web /var/www/ekar

```

```bash
systemctl show -p User -p Group -p WorkingDirectory ekar
#Should show User=web, WorkingDirectory=/var/www/ekar.
```

if something breaks, fastest debug

App won’t start

```bash
sudo journalctl -u ekar -e --no-pager

```

Nginx shows 403 for denied.html/images/media

```bash
sudo tail -n 100 /var/log/nginx/error.log
sudo -u www-data test -r /var/www/ekar/public/denied.html; echo $?
```

npm permissions errors (EACCES)
```bash
sudo find /var/www/ekar -maxdepth 2 -not -user web -ls | head
sudo chown -R web:web /var/www/ekar
```

