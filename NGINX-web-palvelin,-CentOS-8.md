## Nginx
Asennetaan Nginx-web-palvelin, v1.14:

Kaikki Nginx tiedostot löytyvät kansiosta **/etc/nginx/**. 

Pääkonfigurointitiedosto on **/etc/nginx/nginx.conf**.

Asennetaan (sudo:na tai pääkäyttäjänä):
```
yum install nginx
```

Otetaan käyttöön ja käynnistetään:

```
sudo systemctl enable nginx
sudo systemctl start nginx
```

Testaus, osoitteessa: **localhost**