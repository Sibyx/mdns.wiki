# Konfigugácia servra

Demo server je virtuálna inštancia na [DigitalOcean](https://www.digitalocean.com/) konfigurovaná nasledovne.

Používame štandardný produkčný Python stack:

- [virtualenv](https://virtualenv.pypa.io/en/latest/) + [Pipenv](https://github.com/pypa/pipenv): Python prostredie
- [Gunicorn](https://gunicorn.org/): Aplikačný server
- [Supervisor](http://supervisord.org/): Sledovanie aplikačného procesu
- [Nginx](https://nginx.org/en/): Reverse proxy

## Používateľ

```bash
sudo useradd mdns

# Homedir
sudo mkdir /home/mdns
sudo chown mdns:mdns /home/mdns
sudo usermod -d /home/mdns mdns

# Default shell
sudo usermod --shell /bin/bash mdns

# Password
sudo passwd mdns

# SSH keys
ssh-keygen -t rsa
```

Vygenerovaný SSH kľúč pridáme ako **GitHub Deploy Key**.

## Nginx

### Inštalácia

```bash
sudo apt install nginx
```

### Firewall konfigurácia

Povolíme iba HTTPS prístup na server (port 443) a aktivujeme firewall.

```bash
sudo ufw allow 'Nginx HTTPS'
sudo ufw enable
```

### Nastavenie služby

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

## Python

Python3 je súčasť tradičnej Ubuntu 18.04 inštalácie na DigitalOcean. My potrebujeme doinštalovať iba niekoľko ďaľších súčastí, ktoré sú potrebné pre prípravu prostredia na beh ablikácie:

- pip
- virtualenv
- Pipenv

```bash
sudo apt install python3-pip python3-venv
```

### Pipenv & Pyenv

[Pipenv](https://github.com/pypa/pipenv) musí byť nainštalovaný pre používateľa, ktorý bude inštalovať aplikáčné závislosti, čiže u nás používateľ `mdns`.

[Pyenv](https://github.com/pyenv/pyenv) je nástroj, ktorý slúži na automatizovanú inštaláciu chýbajúcich Python interprétov. Pipenv ho používa ak verzia chýba interprét definovaný v Pipfile.

```bash
# Log in as application user
su mdns

# Install pipenv locally
pip3 install pipenv --user

# Install Pyenv using pyenv-installer
curl https://pyenv.run | bash
```

Musíme upraviť systémovú `$PATH` premennú aby načítavala user installed pip balíčky. Docielime tak vytvorením súboru `.bashrc` v domovskom adresáry používateľa `mdns` s nasledujúcim obsahom:

```bash
export PYTHON_BIN_PATH="$(python3 -m site --user-base)/bin"
export PATH="$PATH:$PYTHON_BIN_PATH"
```

## PostgreSQL

### Inštalácia

```bash
sudo apt install postgresql postgresql-contrib
sudo uwf enable postgresql
systemctl enable postgresql
systemctl start postgresql
```

### Vytovrenie používateľa

```bash
sudo useradd jdubec
sudo su postgresql
psql

CREATE USER jdubec WITH PASSWORD 'password';
CREATE DATABAE jdubec OWENR jdubec;

\q
```