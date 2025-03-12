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

### HQ-RTR DHCP
````
apt update && apt install -y isc-dhcp-server
````

````
nano /etc/init.d/isc-dhcp-server
````


````
echo "INTERFACES="/20"/" > /etc/init.d/isc-dhcp-server
````

````
nano /etc/dhcp/dhcpd.conf
````

````
subnet 192.168.10.0 netmask 255.255.255.240 {
  range 192.168.10.2 192.168.10.2;
  option routers 192.168.10.1;
  option domain-name-servers 192.168.100.2;
  server-name "au-team.irpo";
  option domain-name "au-team.irpo";
}
````

````
systemctl restart isc-dhcp-server
````

### HQ-SRV DNSMASQ

````
apt update && apt install -y dnsmasq
````

````
nano /etc/resolv.conf
````

````
nameserver 10.0.1.4
````

````
nano /etc/dnsmasq.conf
````

````
domain=au-team.irpo

server=/au-team.irpo/192.168.200.2

server=10.0.1.4

host-record=hq-rtr.au-team.irpo,192.168.100.1
host-record=hq-srv.au-team.irpo,192.168.100.2
host-record=hq-cli.au-team.irpo,192.168.10.2

host-record=br-rtr.au-team.irpo,hq-rtr.au-team.irpo
host-record=br-srv.au-team.irpo,hq-rtr.au-team.irpo

cname=wiki.au-team.irpo,hq-rtr.au-team.irpo
cname=moodle.au-team.irpo,irpo.au-team.irpo
````
````
nano /usr/share/dnsmasq/init-system-common
````
Нужно найти строку 
````
DNSMASQ_OPTS="${DNSMASSQ_OPTS} --local-service"
и превратить в 
DNSMASQ_OPTS="${DNSMASSQ_OPTS} "
````

````
systemctl restart dnsmasq
````


### Время на тачках Кчаууу 
<img src="https://github.com/user-attachments/assets/316cee62-8d4c-45ab-bbf2-db9457f48fab" width="150" height="150" />

````
timedatectl status
````
Если не Asia/Yekaterinburg то
````
timedatectl  set-timezone Asia/Yekaterinburg
````

# MOODLE EPTA 2

### BR-SRV

````
apt update && apt install -y samba* krb5* winbind smbclient
````

````
hostname
````
Ожидается ответ
br-srv.au-team.irpo

````
domainname au-team.irpo
````

Сброс самбы
````
rm -f /etc/samba/smb.conf
````

````
rm -rf /var/lib/samba
````

````
rm -rf /var/cache/samba/
````

````
mkdir -p /var/lib/samba/sysvol
````

````
ip link delete docker0
````

Настройка самбы 

````
Samba-tool --realm=au-team.irpo --domain=au-team –adminpass=”PAssw0rd” --dnsbackend=SAMBA_INTERNAL --option=”dns forwrder=192.168.100.2” --server-role=dc 
````
Обязательно reboot
````
reboot
````

````
samba-tool domain info 127.0.0.1
````

### CLI

удалить бред

````
apt-get remove alterator-datetime
````

````
apt-get update && apt-get install -y task-auth-ad-sssd
````

Потом тестим 

````
cat /etc/resolv.conf
````

⚠️⚠️ До того как написать host нужно сделать Это⚠️⚠️

на всех машинах а именно HQ-RTR,BR-RTR,HQ-SRV,BR-SRV,CLI
в /etc/resolv.conf прописать 192.168.100.2

````
host au-team.irpo
````

### Настройка AD CLI

![image](https://github.com/user-attachments/assets/ed2e7e8f-19cc-4cac-947e-042884cc922a)

![image](https://github.com/user-attachments/assets/ab33ede4-8355-4e8c-970e-e31972efe6be)

![image](https://github.com/user-attachments/assets/d782c86d-bd50-456d-a32f-892d5fb00abd)

![image](https://github.com/user-attachments/assets/530bcd43-0584-4429-94a3-e283a1be2deb)

![image](https://github.com/user-attachments/assets/eb27bd43-6f48-402b-ba6d-f444f091e720)


### HQ-CLI
````
kinit Administrator
````

````
id
````

````
klist
````

````
apt-get install -y admc
````
⚠️Если не работает то ⚠️
````
nano /etc/krb5.conf
````
![image](https://github.com/user-attachments/assets/c2d2d432-cf84-4dad-b251-a0dc3d5a9f36)

ПИШЕМ 
````
admc
````
Создаем пять юзеров ⚠️
![image](https://github.com/user-attachments/assets/5874f564-7f1e-42b9-9a59-82c31209d9a5)
![image](https://github.com/user-attachments/assets/3af57a4c-27ab-4f24-98c9-29604a177cea)


После идем в cmd

````
nano /etc/sudoers 
````
Пишем в конце
````
%hq ALL=(ALL) NOPASSWD: /bin/cat, /bin/grep, /usr/bin/id
````

### HQ-SRV MDADM

````
lsblk
````

````
apt-update && apt install mdadm
````

````
lsblk
````

````
mdadm --create --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
````

````
cat /proc/mdstat
````


````
mdadm --detail --scan | tee -a /etc/mdadm.conf
````

````
mkfs.ext4 /dev/md0
````

````
mkdir -p /raid5
````

````
mount -a
````

````
apt update && apt install -y nfs-kernel-server
````

````
mkdir -p /raid5/nfs
````

````
chmod 777 /raid/nfs
````
Отредачить Exports

````
nano /etc/exports
````

Добавить строку

````
/raid5/nfs *(rw,sync,no_subtree_check)
````

Применить

````
exportfs -ra
````

````
systemctl restart nfs-kernel-server
````

### Hq-cli Монтирование

cmd

````
mkdir -p /mnt/nfs
````

Добавить строку

````
nano /etc/fstab
````
````
hq-srv.au-team.irpo:/raid5/nfs /mnt/nfs nfs defaults 0 0
````

````
df -h | grep /mnt/nfs
````


### Chrony server HQ-RTR 

````
apt install -y chrony
````

````
nano /etc/chrony/chrony.conf
````

Коментим 
````
#pool 2.debian.pool.ntp.org iburst
````
Добовляем

````
server 127.0.0.1 iburst prefer
hwtimestamp *
local stratum 5
allow 0/0
````
> ***Примечание:*** где: server 127.0.0.1 iburst prefer - указываем сервером синхронизации самого себя, 
опция «iburst» принудительно отправляет сразу несколько пакетов для точности синхронизации, 
опция «prefer» говорит о том, что это будет предпочитаемый сервер; 
hwtimestamp * - опция, чтобы сетевой интерфейс считал собственный источник времени верным и синхронизировал клиентов с ним; 
local stratum 5 - устанавливаем для себя значение по stratum = 5; 
allow - кому разрешается подключаться к серверу и запрашивать время: чтобы не перечеслять все используемые в задании IPv4 и IPv6 сети, используется 0/0 и ::/0; 
(закомментированный блок писать не надо, как пример описание всех используемых в задании сетей) • Запускаем и добавляем в автозагрузку службу chronyd: И не забываем рестартать сервис
.

````
systemctl enable --now chrony
````


````
systemctl restart chrony
````

````
chronyc sources
````

### Chrony client  HQ-SRV BR-SRV BR-RTR:

````
apt install -y chrony
````

````
nano /etc/chrony/chrony.conf
````

Коментим 
````
#pool 2.debian.pool.ntp.org iburst
````
Пишем 
````
server 192.168.100.1 iburst prefer
````
> ***Примечание:*** где:
192.168.100.1 - IPv4 адрес HQ-R;

````
systemctl enable --now chrony
````


````
systemctl restart chrony
````

НА HQ-RTR ПИШЕМ
````
chronyc clients
````

### Ansible BR-SRV

````
apt update && apt install -y ansible
````
Создаем папку !!
````
mkdir -p /etc/ansible
````
Создаем конфиг
````
nano /etc/ansible/hosts
````
Пишем в конфиг
````
[hq]
HQ-SRV ansible_host=hq-srv.au-team.irpo
HQ-CLI ansible_host=hq-cli.au-team.irpo
HQ-RTR ansible_host=hq-rtr.au-team.irpo

[br]
BR-RTR ansible_host=br-rtr.au-team.irpo

````

### SSH  
⚠️nameserver везде сделать 192.168.100.2⚠️

BR-SRV
````
ssh-keygen -t rsa -b 2048
````
Копируем ssh-key
````
ssh-copy-id hq-rtr.au-team.irpo
````

````
ssh-copy-id hq-srv.au-team.irpo
````

````
ssh-copy-id hq-cli.au-team.irpo
````

````
ssh-copy-id br-rtr.au-team.irpo
````

### тесты ansible
br-srv
````
ansible all -m ping
````
![image](https://github.com/user-attachments/assets/919bbb55-f321-491a-b181-9880f793cccc)
ждем такой ответ

### Docker BR-SRV moodle
````
apt update && apt install -y docker.io docker-compose
````

````
systemctl enable --now docker.service
````

Создаем авто деплой
````
nano ~/wiki.yml
````
КОНФИГ WIKI.YML
````
version: '3'
services:
  MediaWiki:
    container_name: wiki
    image: mediawiki
    restart: always
    ports:
      - 8000:80
    links:
      - database
    volumes:
      - images:/var/www/html/images
      # - ./LocalSettings.php:/var/www/html/LocalSettings.php

  database:
    container_name: db
    image: mariadb
    restart: always
    environment:
      MYSQL_DATABASE: mediawiki
      MYSQL_USER: wiki
      MYSQL_PASSWORD: DEP@ssw0rd
      MYSQL_RANDOM_ROOT_PASSWORD: 'yes'
    volumes:
      - dbvolume:/var/lib/mariadb

volumes:
  images:
  dbvolume:
    external: true
````

Устоновка СУБД

````
apt install –y mariadb-*
````

````
docker volume create dbvolume 
````

````
docker-compose -f wiki.yml up -d
````
Проверка
````
docker ps
````
MediaWiki должна быть доступна извне через порт 8080 HQ-R: 
#### Идем на hq-cli все еще wiki
cmd
````
nano /etc/hosts
````
делаем локальный dns
````
192.168.200.2 mediawiki.au-team.irpo mdeiawiki
````

чапаем в браузер легендарную лису 
и тут такая возня
http://mediawiki.au-team.irpo:8080

![image](https://github.com/user-attachments/assets/93398004-e81d-43b2-9369-eaaa1ad26723)
![image](https://github.com/user-attachments/assets/29e02fc8-0924-43f1-abef-805bb58cc3c5)

> ***Примечание:*** • Заполняем параметры подключение к Базе Данных в соответствие с заданными переменными окружения в wiki.yml, которые соответствуют требованиям задания:

![image](https://github.com/user-attachments/assets/3549e834-368d-4aa1-9702-70153914ede0)

![image](https://github.com/user-attachments/assets/efbcfebc-c36d-4d7e-9eac-24ebae3ba651)


Заполняем необходимые сведения
![image](https://github.com/user-attachments/assets/8264beb1-9a87-4fc4-8b8d-6eea10f15d6d)

![image](https://github.com/user-attachments/assets/bfe6f4bc-5870-4854-bac2-dbf87f0ab16b)
> ***Примечание:*** • После чего будет автоматически скачен файл LocalSettings.php - который необходимо передать на HQ-SRV в домашнюю директорию пользователя root туда же где лежим wiki.yml:

![image](https://github.com/user-attachments/assets/8bb073f5-cf39-4136-8931-c47c050a5c78)

 Забираем файл LocalSettings.php с CLI: scp 
user@192.168.10.2:~/Download/LocalSettings.php


![image](https://github.com/user-attachments/assets/a643d3b9-1761-4393-9e91-0a13727f0950)


• Передаём его на HQ-SRV: scp LocalSettings.php admin@11.11.11.11:/tmp HQ-SRV: • Проверяем:
````
ls /tmp/
````
Ответ такой : LocalSettings.php

Пишем 
````
pwd
````

````
ls
````
ответ : LocalSettings.php , Tmp, wiki.yml

Идем в wiki.yml
````
nano ~/wiki.yml
````
Нужно ракоментить
````
# - ./LocalSettings.php:/var/wwww/html/LocalSettings.php
````
Убираем #
Перезапускаем сервисы средствами docker-compose: 

````
docker-compose -f wiki.yml stop
````

````
docker-compose -f wiki.yml up -d
````

Идем на Cli
