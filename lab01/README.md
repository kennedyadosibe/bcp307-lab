# BCP307 - Workshop 01 - lin-srv01

Ubuntu 24.04 (bento/ubuntu-24.04) - Host-Only 192.168.56.10/24 - 2 CPU, 2048MB RAM
Extra disks: 3 x 10GB for Workshop 02 (RAID and LVM)

## Files
- Vagrantfile - Infrastructure as Code for VM
- 01-netcfg.yaml - Netplan static IP (eth1 192.168.56.10/24, eth0 DHCP)
- 01-hardened.conf - SSH hardening
- lab01-log.txt - Command log and sign-off proofs

## How to run
cd bcp307-lab
vagrant up lin-srv01
ssh -i $HOME/.ssh/id_ed25519 vagrant@192.168.56.10

## Part 6 Sign-off (verified 05-Dec-2026)
- ping 192.168.56.10: Reply, 0% loss, 1ms avg
- VBoxManage list hostonlyifs: 192.168.56.1 / 255.255.255.0
- ssh -o PubkeyAuthentication=no: Permission denied (publickey) - password blocked
- ssh -i key hostname: lin-srv01 - key works

## Part 5 Break-Fix RCA
- Cause: chmod -R 777 ~/.ssh made .ssh world-readable/writable, SSH ignored key (fail-closed)
- Evidence: journalctl -u ssh / var/log/auth.log - Authentication refused: bad ownership or modes for authorized_keys
- Fix (via VirtualBox console, SSH was down): chmod 700 ~/.ssh ; chmod 600 ~/.ssh/authorized_keys
- Lesson: 700 for .ssh, 600 for authorized_keys. Never chmod -R 777. Use console when SSH is down. Check logs first.
