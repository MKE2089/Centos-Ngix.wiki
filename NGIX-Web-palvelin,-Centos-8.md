## Nginx
Asennetaan Nginx-web-palvelin:

Kaikki Nginx tiedostot löytyvät kansiosta **/etc/nginx/**. 

Pääkonfigurointitiedosto on **/etc/nginx/nginx.conf**.

Asennetaan:
```
yum install nginx
```

Otetaan käyttöön ja käynnistetään:

```
sudo systemctl enable nginx
sudo systemctl start nginx
```

Testaus, osoitteessa: **localhost**