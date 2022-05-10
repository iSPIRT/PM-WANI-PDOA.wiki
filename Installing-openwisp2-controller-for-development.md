# Installing openwisp2-controller for development 
Based on https://github.com/openwisp/openwisp-controller#install-development-version

Install system dependencies

```console
sudo apt update
sudo apt install -y sqlite3 libsqlite3-dev openssl libssl-dev postgresql postgresql-contrib
sudo apt install -y gdal-bin libproj-dev libgeos-dev libspatialite-dev libsqlite3-mod-spatialite
sudo apt install -y chromium
```
Fork and clone the forked repository:

```console
git clone git://github.com/<your_fork>/openwisp-controller
```
Navigate into the cloned repository:
```console
cd openwisp-controller/
```
Launch Redis:
```console
docker-compose up -d redis
```
Setup and activate a virtual-environment. (we'll be using virtualenv)

```console
python -m virtualenv env
source env/bin/activate
```

Make sure that you are using pip version 20.2.4 before moving to the next step:
```console
pip install -U pip wheel setuptools
```

Install development dependencies:

Note: add ```postgis ```to ```requirements-test.txt```
```console
pip install -e .
pip install -r requirements-test.txt
sudo npm install -g jshint stylelint
```
Install WebDriver for Chromium for your browser version from https://chromedriver.chromium.org/home and Extract chromedriver to one of directories from your $PATH (example: ~/.local/bin/).

Make sure Postgres is working
```console
sudo -u postgres -i
postgres@saurabh-B85M-D3H:~$ psql
```

List databases
```console
postgres=# \l
                             List of databases
   Name    |  Owner   | Encoding | Collate | Ctype |   Access privileges  
-----------+----------+----------+---------+-------+-----------------------
 postgres  | postgres | UTF8     | en_IN   | en_IN |
 template0 | postgres | UTF8     | en_IN   | en_IN | =c/postgres          +
           |          |          |         |       | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_IN   | en_IN | =c/postgres          +
           |          |          |         |       | postgres=CTc/postgres
(3 rows)
```
Create new user
```console
postgres=# create database openwisp2;
CREATE DATABASE
postgres=# create user openwisp2 with encrypted password 'mysecretpass';
CREATE ROLE
postgres=# grant all privileges on database openwisp2 to openwisp2;
GRANT
```
Modification for postgis
```console
postgres=# \c openwisp2
You are now connected to database "openwisp2" as user "postgres".
openwisp2=# create extension postgis;
CREATE EXTENSION
```


Create the following ```local_settings.py``` in ```openwisp-controller/tests/openwisp2/local_settings.py```
```console
DATABASES = {
   'default': {
       'ENGINE': 'django.contrib.gis.db.backends.postgis',
       'NAME': 'openwisp2',
       'USER': 'openwisp2',
       'PASSWORD': 'mysecretpass',
       'HOST': 'localhost',
       'PORT': '5432'
   },
}
```

Create database:
```console
cd tests/
./manage.py migrate
./manage.py createsuperuser
```

Launch celery worker (for background jobs):
```console
celery -A openwisp2 worker -l info
```
Launch development server:
```console
./manage.py runserver 0.0.0.0:8000
```
