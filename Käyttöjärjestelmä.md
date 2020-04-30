# Centos 8 linux
Pääkäyttäjän salasana: Q2werty

Käyttäjä: Marko Muuro / tunnus: markom

Käyttäjän salasana: Q2werty


Prosessorit: 2

Muisti: 2Gb

Levytila: 20Gb

Tyyppi: Typical

Asennettu Open-vm-ware Tools (sudo:lla tai tässä suoraan pääkäyttäjänä)
```
yum install open-vm-tools
```

***

Asennetaan Webmin


## Webmin
Luodaan repot:

```
nano /etc/yum.repos.d/webmin.repo
```

Laitetaan tiedostoon seuraavat rivit:

```
[Webmin]
name=Webmin Distribution Neutral
#baseurl=https://download.webmin.com/download/yum
mirrorlist=https://download.webmin.com/download/yum/mirrorlist
enabled=1
```
Tuodaan GPG-avain:

```
rpm --import http://www.webmin.com/jcameron-key.asc
```

Asennetaan:

```
dnf install webmin
```

Puukotetaan palomuuriin reiät:
```
firewall-cmd --zone=public --add-port=10000/tcp
firewall-cmd --runtime-to-permanent
```

Sivun lataus
https://localhost:10000/

## Nginx
Asennetaan Nginx-web-palvelin:

Kaikki Nginx tiedostot löytyy kansiosta **/etc/nginx/**. 

Pääkonfigurointitiedosto Nginx in **/etc/nginx/nginx.conf**.