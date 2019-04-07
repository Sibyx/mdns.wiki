# Konfigugácia servra

Demo server je virtuálna inštancia na [DigitalOcean](https://www.digitalocean.com/) konfigurovaná nasledovne.

Používame štandardný produkčný Python stack:

- [virtualenv](https://virtualenv.pypa.io/en/latest/) + [Pipenv](https://github.com/pypa/pipenv): Python prostredie
- [Gunicorn](https://gunicorn.org/): Aplikačný server
- [Supervisor](http://supervisord.org/): Sledovanie aplikačného procesu
- [Nginx](https://nginx.org/en/): Reverse proxy

## Používateľ

``
# Creation
sudo useradd mdns

# Homedir
mkdir /var/www/mdns
chown mdns:mdns /var/www/mdns
usermod -d /var/www/mdns mdns

# Default shell
usermod --shell /bin/bash mdns

# Password
passwd mdns

# SSH keys
ssh-keygen -t rsa
```

Vygenerovaný SSH kľúč pridáme ako **GitHub Deploy Key**.

## Nginx

### Inštalácia

```
sudo apt install nginx
```

### Firewall konfigurácia

Povolíme iba HTTPS prístup na server (port 443) a aktivujeme firewall.

```
sudo ufw allow 'Nginx HTTPS'
sudo ufw enable
```

### Nastavenie služby

```
sudo systemctl enable nginx
sudo systemctl start nginx
```