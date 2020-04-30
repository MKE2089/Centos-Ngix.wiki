# Centos 8 linux
Pääkäyttäjän salasana: Q2werty
Käyttäjä: Marko Muuro / tunnus: markom
Käyttäjän salasana: Q2werty

Prosessorit: 2
Muisti: 2Gb
Levytila: 20Gb
Tyyppi: Typical

Asennettu Open-vm-ware Tools pääkäyttäjänä
```
yam install open-vm-tools
```




# XGinx
Kaikki Nginx tiedostot löytyy kansiosta /etc/nginx/. Pääkonfigurointitiedosto Nginx in /etc/nginx/nginx.conf.

Luodaan repot:
```
nano /etc/yum.repos.d/webmin.repo
```
rpm --import http://www.webmin.com/jcameron-key.asc

Asennetaan:
```
dnf install webmin
```

Sivun lataus
https://localhost:10000/

Palomuurin reiät:
firewall-cmd --zone=public --add-port=10000/tcp

firewall-cmd --runtime-to-permanent