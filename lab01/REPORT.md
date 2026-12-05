# BCP307 Workshop 01 - Lab Report
## Student: Kennedy Adosibe | VM: lin-srv01 | Date: 05-Dec-2026

### 1. Objective
Build a reproducible Ubuntu 24.04 server (lin-srv01) with static Host-Only IP, hardened SSH, and prove password login is blocked while key login works.

### 2. Infrastructure as Code
All infrastructure is defined in code, not manual clicks. The Vagrantfile defines the VM, CPU/RAM, Host-Only network, and 3 extra disks for Workshop 02. Netplan file defines the IP. SSH config file defines hardening. Anybody fit destroy and rebuild the same VM with vagrant up.

Files: Vagrantfile, 01-netcfg.yaml, 01-hardened.conf

### 3. Network Design
- eth0: NAT + DHCP - for internet / apt updates
- eth1: Host-Only 192.168.56.10/24 - for lab SSH, stable IP
- Host: VirtualBox Host-Only Adapter 192.168.56.1/24
- Why Host-Only: VM is isolated from school/home WiFi, but host can still SSH to it. Static IP makes automation and SSH predictable.

### 4. Implementation Steps
1. Created project folder bcp307-lab/lab01
2. Wrote Vagrantfile (bento/ubuntu-24.04, 2 CPU, 2048MB RAM, 3x10GB disks)
3. vagrant up lin-srv01
4. Copied 01-netcfg.yaml to /etc/netplan/ and ran netplan apply
5. Verified with ip a and ping from host
6. Copied 01-hardened.conf to /etc/ssh/sshd_config.d/ and restarted ssh
7. Tested key login and password-blocked login

### 5. SSH Hardening
PermitRootLogin no - stops direct root attack
PasswordAuthentication no - stops brute-force password guessing
PubkeyAuthentication yes + AuthenticationMethods publickey - only key allowed
MaxAuthTries 3 - limits guessing
X11Forwarding no - reduces attack surface

### 6. Break-Fix RCA (Part 5)
Problem: After chmod -R 777 ~/.ssh, key login stopped working.
Cause: SSH is fail-closed. If .ssh is world-writable, SSH no trust authorized_keys again.
Evidence: journalctl -u ssh showed Authentication refused: bad ownership or modes for authorized_keys
Fix: Used VirtualBox console (SSH was down) to run chmod 700 ~/.ssh and chmod 600 ~/.ssh/authorized_keys
Lesson: Never chmod -R 777 on .ssh. Correct is 700 for folder, 600 for authorized_keys. When SSH is down, use console. Check logs first.

### 7. Verification / Sign-off (Part 6)
- ping 192.168.56.10: Reply, 0% loss, 1ms avg
- VBoxManage list hostonlyifs: 192.168.56.1 / 255.255.255.0
- ssh -o PubkeyAuthentication=no: Permission denied (publickey)
- ssh -i key hostname: lin-srv01

### 8. Conclusion
Workshop 01 is complete and reproducible. VM builds from code, IP is static, SSH allows only key login, and the break-fix is documented with evidence and fix.

### Appendix - Repo
https://github.com/kennedyadosibe/bcp307-lab

### Appendix A - Commands Used

| Command | Meaning |
| --- | --- |
| vagrant up / halt / status / ssh / destroy | Start, safely stop, show state, log in to, or delete the VM. |
| hostnamectl | Show the server's name, OS and kernel. |
| ip -brief addr | Short list of network interfaces and their addresses. |
| lsblk | List disks, partitions and logical volumes. |
| ping -c 3 HOST | Send 3 test packets to check connectivity (on Windows, ping HOST). |
| sudo | Run a command as administrator (root). |
| cat FILE | Print a file's contents. |
| tee FILE | Write text into FILE (used with sudo to write protected files). |
| chmod 600 / 700 | Set permissions so that only the owner can read/write (600) or enter (700). |
| netplan generate / try | Check Netplan syntax / apply it temporarily with automatic rollback. |
| ssh-keygen -t ed25519 | Create an Ed25519 key pair (private + public). |
| ssh -i KEY user@host | Log in with a specific private key. |
| sshd -t / sshd -T | Test the SSH server config / print the settings in effect. |
| systemctl reload ssh | Make the SSH server re-read its config without dropping sessions. |
| journalctl -u ssh | Read the SSH service's log. |
