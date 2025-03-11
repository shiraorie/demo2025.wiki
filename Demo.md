### Наша задача разными схэмами обмануть эту гребаную лабалаторку :rocket:


![image](https://github.com/user-attachments/assets/e7485aff-1f4f-405d-8f19-3b5c757c3dd4)

![image](https://github.com/user-attachments/assets/b98e16b5-2f6b-4a10-bdd5-fc3c31b0f139)


### HQ-RTR
```bash
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
````
```bash
nano /etc/network/interfaces
```
HQ-RTR INTERFACES
````
auto ens18
iface ens18 inet static
address 172.16.4.2/28
gateway 172.16.4.1

auto ens19
iface ens19 inet static
address 192.168.100.1/26

auto tun0
iface tun0 inet tunnel
mode gre
address 172.16.100.1
netmask 255.255.255.252
local 172.16.4.2
endpoint 172.16.5.2
ttl 255
````

````
systemctl restart networking
````

````
nano /etc/sysctl.conf || echo "net.ipv4.ip_forward=1" > /etc/sysctl.conf
````


````
nano /etc/nftables.conf
````
Nftables.conf
````
*** policy accept
table inet nat {
chain postrouting {
   type nat hook postrouting prioirty srcnat
   oif "ens18" ip saddr { 192.168.100.0/26, 192.168.10.0/28} masquerade
  }
}
````

````
systemctl enable --now nftables
````

````
/etc/nftables.conf
````

````
sysctl -p
````

````
apt update && apt install frr -y
````
Настройка фрр
````
nano /etc/frr/daemons
````

````
systemctl restart frr
````

Конфигурация фрр HQ-RTR

````
1. vtysh
2. conf t
3.router ospf
4.passive-interface default
4.network 192.168.100.0/26 area 0
5.network 192.168.10.0/28 area 0
6.network 172.16.100.0/30 area 0
7.int tun0
8.ex
9.line vty
10.password P@ssw0rd
11.end
````

````
systemctl restart frr
````

````
systemctl ENABLE --now frr
````

### BR-RTR

```bash
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
````
```bash
nano /etc/network/interfaces
```
HQ-RTR INTERFACES
````
auto ens18
iface ens18 inet static
address 172.16.5.2/28
gateway 172.16.5.1

auto ens19
iface ens19 inet static
address 192.168.200.1/27

auto tun0
iface tun0 inet tunnel
mode gre
address 172.16.100.2
netmask 255.255.255.252
local 172.16.5.2
endpoint 172.16.4.2
ttl 255
````

````
systemctl restart networking
````

````
nano /etc/sysctl.conf || echo "net.ipv4.ip_forward=1" > /etc/sysctl.conf
````


````
nano /etc/nftables.conf
````
Nftables.conf
````
*** policy accept
table inet nat {
chain postrouting {
   type nat hook postrouting prioirty srcnat
   oif "ens18" ip saddr { 192.168.200.0/27 } masquerade
  }
}
````

````
systemctl enable --now nftables
````

````
/etc/nftables.conf
````

````
sysctl -p
````

````
apt update && apt install frr -y
````
Настройка фрр
````
nano /etc/frr/daemons
````

````
systemctl restart frr
````

Конфигурация фрр BR-RTR

````
1. vtysh
2. conf t
3.router ospf
4.network 192.168.200.0/27 area 0
5.network 172.16.100.0/30 area 0
6.passive-interface default
7.int tun0
8.ex
9.line vty
10.password P@ssw0rd
11.end
````

````
systemctl restart frr
````

````
systemctl ENABLE --now frr
````

### HQ-SRV

````
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
````

````
nano /etc/network/interfaces
````

HQ-SRV INTERFACES
````
auto ens18
iface ens18 inet static
address 192.168.100.2/26
gateway 192.168.100.1
````


````
systemctl restart networking
````

### BR-SRV


````
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
````

BR-SRV INTERFACES
````
auto ens18
iface ens18 inet static
address 192.168.200.2/27
gateway 192.168.200.1
````

````
systemctl restart networking
````

### HQ-SRV И BR-SRV
````
apt install sudo
````

````
useradd -u 1010 -m -s /bin/bash sshuser
````

````
passwd sshuser
````
P@ssword - Пароль

````
echo "sshuser ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
````

### HQ-RTR и BR-SRV

````
apt install sudo
````

````
useradd -u 1010 -m -s /bin/bash net_admin
````

````
passwd net_admin
````
P@ssword - Пароль

````
echo "net_admin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
````

### HQ-SRV BR-SRV
````
apt install openssh-server openssh-client
````

````
nano /etc/ssh/sshd_config
````
:warning::warning::warning:Перемога:warning::warning:
Типо нада менять порт но нам по:rocket:уй
````
Port 2025
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/issue.net
````

````
echo "Authorized access only" > /etc/issue.net
````
````
systemctl restart sshd
````


