**UBUNTU 18.04**

Server setup

```
#add-apt-repository ppa:jonathonf/python-3.6
apt-get update
adduser pretalx --disabled-password --home /var/pretalx
```

```
apt-get install -y python3.6 python3.6-dev python3.6-venv redis-server mysql-server-5.7 mysql-client-5.7 git build-essential libssl-dev gettext libmysqlclient-dev libpq-dev locales libmemcached-dev build-essential python3-pip 
# when prompted, set the root password for mysql

#wget https://bootstrap.pypa.io/get-pip.py
#python3.6 get-pip.py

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
url = http://cfp.goodes.me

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
python3.6 -m venv venv
source ~/venv/bin/activate
pip install -U pip setuptools wheel redis gunicorn mysqlclient
mkdir -p /var/pretalx/data/{media,logs}
git clone https://github.com/goodes/pretalx.git
cd ~/pretalx/src
python3.6 setup.py develop
cd
python3.6 -m pretalx migrate
python3.6 -m pretalx rebuild
python3.6 -m pretalx init
```

as root
```
cat > /etc/systemd/system/pretalx-web.service << EOL
[Unit]
Description=pretalx web service
After=network.target

[Service]
User=pretalx
Group=pretalx
Environment="VIRTUAL_ENV=/var/pretalx/venv"
Environment="PATH=/var/pretalx/venv/bin:/usr/local/bin:/usr/bin:/bin"
ExecStart=/var/pretalx/venv/bin/gunicorn pretalx.wsgi \
                      --name pretalx --workers 5 \
                      --max-requests 1200  --max-requests-jitter 50 \
                      --log-level=info --bind=127.0.0.1:8345
WorkingDirectory=/var/pretalx
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOL

cat > /etc/systemd/system/pretalx-worker.service << EOL
[Unit]
Description=pretalx background worker
After=network.target

[Service]
User=pretalx
Group=pretalx
Environment="VIRTUAL_ENV=/var/pretalx/venv"
Environment="PATH=/var/pretalx/venv/bin:/usr/local/bin:/usr/bin:/bin"
ExecStart=/var/pretalx/venv/bin/celery -A pretalx.celery_app worker -l info
WorkingDirectory=/var/pretalx
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOL

systemctl daemon-reload
systemctl enable pretalx-web  pretalx-worker
systemctl start pretalx-web  pretalx-worker

```

nginx

```
apt-get install -y nginx

cat > /etc/nginx/conf.d/pretalx.conf << EOL
EOL