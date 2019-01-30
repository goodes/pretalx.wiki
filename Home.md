Server setup

```
add-apt-repository ppa:jonathonf/python-3.6
apt-get update
adduser pretalx --disabled-password --home /var/pretalx
apt-get install  python3.6 python3.6-dev python3.6-venv redis-server mysql-server-5.7 mysql-client-5.7 git build-essential libssl-dev gettext libmariadb-client-lgpl-dev libpq-dev locales libmemcached-dev build-essential 
# when prompted, set the root password for mysql
wget https://bootstrap.pypa.io/get-pip.py
python3.6 get-pip.py
mkdir /etc/pretalx
touch /etc/pretalx/pretalx.cfg
chown -R pretalx:pretalx /etc/pretalx/
chmod 0600 /etc/pretalx/pretalx.cfg
```

run `mysql -u root -p`
```
CREATE DATABASE pretalx DEFAULT CHARACTER SET utf8mb4 DEFAULT COLLATE utf8mb4_general_ci;
GRANT ALL PRIVILEGES ON pretalx.* TO pretalx@'localhost' IDENTIFIED BY 'pretalxpwd';
FLUSH PRIVILEGES;
```
