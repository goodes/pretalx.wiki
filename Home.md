Server setup

```
add-apt-repository ppa:jonathonf/python-3.6
apt-get update
adduser pretalx --disabled-password --home /var/pretalx
apt-get install  python3.6 python3.6-dev python3.6-venv redis-server mysql-server-5.7 mysql-client-5.7 git build-essential libssl-dev gettext libmysqlclient-dev libpq-dev locales libmemcached-dev build-essential 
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

```
cat > /etc/pretalx/pretalx.cfg << EOL
[filesystem]
data = /var/pretalx/data
media = /var/pretalx/data/media
logs = /var/pretalx/data/logs

[site]
debug = False
url = https://cfp.goodes.me

[database]
backend = mysql
name = pretalx
user = pretalx
password = pretalxpwd
host = localhost
port = 5432

#[mail]
#from = admin@localhost
#host = localhost
#port = 25
#user = admin
#password = something
#tls = False
#ssl = True

[celery]
backend = redis://127.0.0.1/1
broker = redis://127.0.0.1/2
EOL
```


`su pretalx -`

```
cd
pip install --user -U pip setuptools wheel redis gunicorn mysqlclient
mkdir -p /var/pretalx/data/media
git clone https://github.com/goodes/pretalx.git
cd ~/pretalx/src
python3.6 setup.py develop --user
cd
python3.6 -m pretalx migrate
```