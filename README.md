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

## How to run Workshop 01
cd bcp307-lab
vagrant up lin-srv01
ssh -i $HOME/.ssh/id_ed25519 vagrant@192.168.56.10

## Repo
https://github.com/kennedyadosibe/bcp307-lab
