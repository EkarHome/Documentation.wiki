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


```bash

# Create a full backup of the current resolved.conf BEFORE changing anything.
# -a preserves permissions/ownership/timestamps (good for restoring safely).
# Appends today’s date (YYYY-MM-DD) so you can keep multiple backups.
cp -a /etc/systemd/resolved.conf /etc/systemd/resolved.conf.bak.$(date +%F)

# Open the config file in an editor to make persistent DNS resolver changes.
# Security note: editing directly works, but a drop-in file is usually cleaner/safer long-term.
nano /etc/systemd/resolved.conf

```

3. add/update these values in the file:
```ini
# This section defines settings for systemd-resolved’s resolver behavior.
[Resolve]

# Disable LLMNR (Link-Local Multicast Name Resolution).
# Security-wise: reduces risk of local-network name spoofing/poisoning attacks
# (LLMNR is often abused on LANs to trick machines into authenticating to attackers).
LLMNR=no

# Disable Multicast DNS (mDNS / “Bonjour” style local discovery).
# Security-wise: reduces local discovery + spoofing surface; servers usually don’t need mDNS.
MulticastDNS=no
```

4. 
```bash

# Restart the resolver service so the new configuration takes effect immediately.
# Security-wise: ensures you’re actually running with the hardened settings (not “pending changes”).
systemctl restart systemd-resolved

# Show current service status and recent logs (without paging).
# Security-wise: confirms it restarted cleanly and helps catch config errors right away.
systemctl status systemd-resolved --no-pager
```

### Remove monarx-agent


```bash
# Stop the Monarx agent service right now.
# Security-wise: immediately halts its running daemon (no more active monitoring/changes/network activity).
systemctl stop monarx-agent

# Disable the Monarx agent from starting automatically on boot.
# Security-wise: prevents it from reappearing after reboot (common persistence mechanism).
systemctl disable monarx-agent

# Purge Monarx packages and their config files (stronger than "remove").
# Security-wise: ensures service configs, unit files, and package-owned settings are deleted (reduces persistence).
apt -y purge monarx-agent monarx-protect monarx-protect-autodetect

# Remove unused dependencies that were installed only for Monarx.
# Security-wise: reduces attack surface by removing extra libraries/tools you no longer need.
apt -y autoremove --purge

# Clean old cached .deb packages from APT.
# Security-wise: mostly hygiene; reduces clutter and removes stale cached installers (not a major security step).
apt -y autoclean

# Check if any Monarx processes are still running.
# Security-wise: verifies the agent truly stopped (malware/agents sometimes restart via another supervisor).
pgrep -a monarx || echo "OK: no monarx processes running"

# Inspect systemd unit status.
# Security-wise: confirms whether the service is gone/disabled or if something is still managing it.
# Note: if the unit is removed, you'll typically see "Unit monarx-agent.service could not be found."
systemctl status monarx-agent --no-pager

# Confirm no Monarx-related ports are listening (example ports shown).
# Security-wise: ensures the agent isn’t exposing local/remote listeners that could be abused.
ss -tulpn | grep -E 'monarx|:1721|:65529' || echo "OK: no monarx ports are listening"

# List extra APT repository definition files.
# Security-wise: third-party repos can re-install packages or introduce supply-chain risk—good to audit.
ls -al /etc/apt/sources.list.d/

# Search APT sources for any Monarx repo entries.
# Security-wise: ensures you’re not leaving a repo behind that could reinstall Monarx on future upgrades.
grep -R "monarx" -n /etc/apt/sources.list /etc/apt/sources.list.d/* 2>/dev/null || echo "OK: no monarx apt entries found"

# Remove the Monarx repository file if it exists.
# Security-wise: prevents APT from fetching Monarx packages again from that source.
rm -f /etc/apt/sources.list.d/monarx.list

# Refresh APT package index after repo changes.
# Security-wise: ensures your package lists reflect the current trusted repositories only.
apt update

# Confirm no Monarx packages remain installed.
# Security-wise: double-verifies the software is fully removed (no leftover packages).
dpkg -l | grep -i monarx || echo "OK: no monarx packages installed"

# Double-check again for running processes by name.
# Security-wise: catches edge cases where something respawned after package removal.
pgrep -a monarx || echo "OK: no monarx processes running"

# Double-check listening ports again.
# Security-wise: ensures nothing is bound to those ports after cleanup (good final validation step).
ss -tulpn | grep -Ei 'monarx|:1721|:65529' || echo "OK: no monarx ports listening"

# List “human” users (UID >= 1000) excluding nobody, with home + shell.
# Security-wise: helps detect suspicious/unauthorized user accounts that could have been created for persistence.
awk -F: '($3>=1000)&&($1!="nobody"){print $1" uid="$3" home="$6" shell="$7}' /etc/passwd
```

### SSH
```bash
# Confirm you are root on the VPS before doing user/system changes.
# Security: avoids permission issues + prevents half-applied config changes.
whoami

# Create a dedicated non-root admin user, set a strong password (even if you disable SSH passwords later).
# Security: least-privilege—reduces risk vs logging in as root.
adduser [uname]  # 

# Add the user to sudo group so they can administer without using root directly.
# Security: privilege separation + sudo logs who did what.
usermod -aG sudo [uname]

# Verify group membership.
# Security: confirms the user can admin before you disable root login.
id [uname]  # Expected: includes sudo

install -d -m 700 -o ekardeploy -g ekardeploy /home/ekardeploy/.ssh
```

```powershell
# Generate a modern Ed25519 keypair with stronger KDF rounds (-a 64) to protect the private key at rest.
# Security: key-based auth is far more resistant to brute-force than passwords.
ssh-keygen -t ed25519 -a 64 -f $env:USERPROFILE\.ssh\[filename] -C "[uname]@ekar"

```
```powershell
# Print the public key so you can copy it to the server.
# Security: you ONLY share the .pub key—never the private key.
type $env:USERPROFILE\.ssh\ekardeploy.pub

```

```bash
# Create .ssh directory if missing.
# Security: SSH will ignore unsafe key files/dirs; correct setup prevents lockouts and avoids accidental exposure.
mkdir -p /home/ekardeploy/.ssh

# Set directory permissions (owner full access only).
# Security: prevents other users from reading/modifying SSH configuration.
chmod 700 /home/ekardeploy/.ssh

# Create authorized_keys file (where allowed public keys live).
touch /home/ekardeploy/.ssh/authorized_keys

# Set file permissions (owner read/write only).
# Security: prevents key tampering or disclosure; SSH may refuse insecure perms.
chmod 600 /home/ekardeploy/.ssh/authorized_keys

# Ensure the user owns the directory and file.
# Security: prevents privilege confusion and SSH refusing the key due to ownership.
chown -R ekardeploy:ekardeploy /home/ekardeploy/.ssh

# Paste the public key into authorized_keys.
# Security: this enables key-only access for that user.
nano /home/ekardeploy/.ssh/authorized_keys
```
```bash

# Re-apply ownership and permissions as a sanity check.
# Security: avoids “bad ownership or modes” errors and prevents accidentally open perms.
chown -R ekardeploy:ekardeploy /home/ekardeploy/.ssh
chmod 700 /home/ekardeploy/.ssh
chmod 600 /home/ekardeploy/.ssh/authorized_keys

```
```powershell
# Remove old host key entry for the IP.
# Security: prevents connecting while your laptop still distrusts the server; use this after rebuild/reinstall.
ssh-keygen -R 85.209.95.66

# Test SSH login using your key.
# Security: ALWAYS confirm key login works in a NEW session before disabling password/root login.
ssh -i $env:USERPROFILE\.ssh\KEY_NAME -o IdentitiesOnly=yes ADMIN_USER@YOUR_VPS_IP

```
```bash
# Backup sshd_config with timestamp.
# Security: fast rollback if you lock yourself out.
cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%F_%H%M%S)

# Confirm backups exist.
ls -al /etc/ssh/sshd_config*

# Edit a drop-in file (cleaner than editing the main config).
# Security: reduces conflicts with package updates and cloud-init defaults.
nano /etc/ssh/sshd_config.d/99-hardening.conf

```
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

```bash
# You’re checking cloud-init’s SSH override file.
# Security: cloud-init can re-enable password auth; you MUST ensure it’s not undoing your hardening.
nano /etc/ssh/sshd_config.d/50-cloud-init.conf
```
```ini
# You’re ensuring password auth is disabled there too.
# Security: avoids cloud-init overriding your drop-in in some setups.
PasswordAuthentication no
```
```bash
# Search all ssh configs for password auth directives.
# Security: “source of truth” is effective config; this finds conflicts/duplicates.
grep -Rni 'PasswordAuthentication' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf

# Tell cloud-init not to allow SSH password auth.
# Security: prevents it from re-enabling passwords on reboot/provision events.
nano /etc/cloud/cloud.cfg.d/99-disable-ssh-passwords.cfg
```
```ini
ssh_pwauth: false
```
```bash# Test sshd configuration syntax BEFORE reloading.
# Security: prevents pushing a broken config that could lock you out.
sshd -t

# Expect 0 (success).
echo $?

# Reload (safer than restart).
# Security: reload applies changes without killing existing SSH sessions.
systemctl reload ssh

# Confirm ssh is healthy.
systemctl status ssh --no-pager

# Show effective settings.
# Security: confirms what sshd is ACTUALLY using (not just what files say).
sshd -T | egrep -i 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|allowusers'

```
```powershell
ssh root@YOUR_VPS_IP #should be blocked
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no ADMIN_USER@YOUR_VPS_IP #should be blocked
ssh -i $env:USERPROFILE\.ssh\KEY_NAME -o IdentitiesOnly=yes ADMIN_USER@YOUR_VPS_IP

```
