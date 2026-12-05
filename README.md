# BCP307 - Lab Portfolio

Kennedy Adosibe - Workshop 01 - lin-srv01

Ubuntu 24.04 (bento/ubuntu-24.04) - Host-Only 192.168.56.10/24 - 2 CPU, 2048MB RAM
Extra disks: 3 x 10GB for Workshop 02 (RAID and LVM)

## Workshops

### Workshop 01 - lin-srv01
Static IP, hardened SSH, break-fix RCA, sign-off proofs.

Open: [lab01/README.md](lab01/README.md)

Files inside lab01:
- Vagrantfile - Infrastructure as Code for VM
- 01-netcfg.yaml - Netplan static IP (eth1 192.168.56.10/24, eth0 DHCP)
- 01-hardened.conf - SSH hardening (no root, no password, key only)
- lab01-log.txt - Command log and sign-off proofs
- REPORT.md - Full lab report

## How to build it yourself

You no need to build the VM by hand. Everything is Infrastructure as Code. Just rebuild am from this repo.

### 1. Prerequisites
Install these for Windows:
- VirtualBox 7.x
- Vagrant 2.4.x
- Git
- PowerShell 5.1 or later
- SSH key: if you no get one, run ssh-keygen -t ed25519

### 2. Clone and start
git clone https://github.com/kennedyadosibe/bcp307-lab.git
cd bcp307-lab/lab01
vagrant up lin-srv01

Vagrant go download bento/ubuntu-24.04, create VM with 2 CPU, 2048MB RAM, attach 3 x 10GB disks, create Host-Only network, and copy your SSH key inside.

### 3. Apply static IP
Inside the VM, Netplan config 01-netcfg.yaml sets eth0 to DHCP and eth1 to 192.168.56.10/24 static.

### 4. Apply SSH hardening
01-hardened.conf sets PermitRootLogin no, PasswordAuthentication no, PubkeyAuthentication yes, AuthenticationMethods publickey, MaxAuthTries 3, X11Forwarding no.

### 5. Verify
From Windows PowerShell:
ping 192.168.56.10
ssh -i $HOME/.ssh/id_ed25519 vagrant@192.168.56.10 hostname

Expected: ping Reply, hostname lin-srv01, password attempt Permission denied.

### 6. Cleanup
vagrant halt lin-srv01
vagrant destroy -f lin-srv01

## Repo
https://github.com/kennedyadosibe/bcp307-lab
