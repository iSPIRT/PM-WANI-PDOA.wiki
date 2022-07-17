# Installing openwisp2-controller for development 
Based on https://github.com/openwisp/openwisp-controller#install-development-version

Install system dependencies

```console
sudo apt update
sudo apt install -y sqlite3 libsqlite3-dev openssl libssl-dev postgresql postgresql-contrib postgis
sudo apt install -y gdal-bin libproj-dev libgeos-dev libspatialite-dev libsqlite3-mod-spatialite python3-pip npm libcairo2 pangocairo-1.0 libpango1.0-0 libpq-dev
sudo apt install -y chromium
sudo snap install docker
sudo pip install virtualenv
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
python3 -m virtualenv env
source env/bin/activate
```

Make sure that you are using pip version 20.2.4 before moving to the next step:
```console
pip install -U pip wheel setuptools
```

Install development dependencies:

Note: add ```postgis ``` and ```psycopg2-binary``` and ``` python-dateutil ``` to ```requirements-test.txt```
```console
pip install -e .
pip install -r requirements-test.txt
sudo npm install -g jshint stylelint
```
Install WebDriver for Chromium for your browser version from [here](https://chromedriver.chromium.org/home) and Extract chromedriver to one of directories from your $PATH (example: ~/.local/bin/).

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
# Integrating openwisp radius with the openwisp controller project
This wiki is mostly following the instructions [here](https://openwisp-radius.readthedocs.io/en/latest/developer/setup.html)
## Pre-requisite
Follow the instructions [here](https://github.com/iSPIRT/PM-WANI-PDOA/wiki/Openwisp2) 

## Install openwisp-radius for development
Stop the development server - Ctrl+c

```
cd ..
git clone git@github.com:<your_fork>/openwisp-radius.git
cd openwisp-radius
pip install -e .
```
## Integrate openwisp-radius with openwisp-controller
Edit openwisp-controller/tests/openwisp2/settings.py
```
@@ -27,11 +27,14 @@ INSTALLED_APPS = [
     'django.contrib.messages',
     'django.contrib.staticfiles',
     'django.contrib.gis',
+    'django.contrib.humanize',
     # all-auth
     'django.contrib.sites',
     'allauth',
     'allauth.account',
     'allauth.socialaccount',
+    'allauth.socialaccount.providers.facebook',
+    'allauth.socialaccount.providers.google',
     'django_extensions',
     # openwisp2 modules
     'openwisp_controller.config',
@@ -60,6 +63,11 @@ INSTALLED_APPS = [
     'rest_framework_gis',
     'django_filters',
     'drf_yasg',
+    'dj_rest_auth',
+    'dj_rest_auth.registration',
+    'openwisp_radius',
+    'private_storage',
     # channels
     'channels',
     # 'debug_toolbar',
@@ -68,6 +76,11 @@ EXTENDED_APPS = ('django_x509', 'django_loci')
 
 AUTH_USER_MODEL = 'openwisp_users.User'
 SITE_ID = 1
+AUTHENTICATION_BACKENDS = (
+    'openwisp_users.backends.UsersAuthenticationBackend',
+)
+
+OPENWISP_RADIUS_FREERADIUS_ALLOWED_HOSTS = ['127.0.0.1']
 
 STATICFILES_FINDERS = [
     'django.contrib.staticfiles.finders.FileSystemFinder',
@@ -109,6 +122,7 @@ USE_L10N = False
 STATIC_URL = '/static/'
 MEDIA_URL = '/media/'
 MEDIA_ROOT = f'{os.path.dirname(BASE_DIR)}/media/'
+PRIVATE_STORAGE_ROOT = os.path.join(MEDIA_ROOT, 'private')
 
 CORS_ORIGIN_ALLOW_ALL = True
```
Edit openwisp-controller/tests/openwisp2/urls.py
```
--- a/tests/openwisp2/urls.py
+++ b/tests/openwisp2/urls.py
@@ -65,6 +65,15 @@ urlpatterns += [
     path('accounts/', include('openwisp_users.accounts.urls')),
     path('api/v1/', include('openwisp_utils.api.urls')),
     path('api/v1/', include(('openwisp_users.api.urls', 'users'), namespace='users')),
+    # openwisp-radius urls
+    path('api/v1/', include('openwisp_utils.api.urls')),
+    path('api/v1/', include('openwisp_users.api.urls')),
+    path('accounts/', include('openwisp_users.accounts.urls')),
+    path('', include('openwisp_radius.urls')),
 ]
 
 urlpatterns += staticfiles_urlpatterns()

```
Edit openwisp-controller/tests/openwisp2/local_settings.py
```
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

REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.ScopedRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        # None by default
        'authorize': None,
        'postauth': None,
        'accounting': None,
        'obtain_auth_token': None,
        'validate_auth_token': None,
        'create_phone_token': None,
        'validate_phone_token': None,
        # Relaxed throttling Policy
        'others': '400/hour',
    },
}

```
Run migrate from openwisp-controller/tests
```
./manage.py migrate

```
Launch server
```
./manage.py runserver

```
## Install Freeradius server
`sudo -s`

`apt update`

`apt install freeradius freeradius-rest`

`apt install freeradius-postgresql`

## Configure Freeradius

Add the following modules
```
cp /etc/freeradius/3.0/mods-available/pap /etc/freeradius/3.0/mods-enabled/pap
cp /etc/freeradius/3.0/mods-available/chap /etc/freeradius/3.0/mods-enabled/chap
cp /etc/freeradius/3.0/mods-available/mschap /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/digest /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/reject /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/always /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/preprocess /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/suffix /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/realm /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/files /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/expiration /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/logintime /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/detail /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/unix /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/exec /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/attr_filter /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/eap /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/rest /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/sql /etc/freeradius/3.0/mods-enabled/.
cp /etc/freeradius/3.0/mods-available/expr /etc/freeradius/3.0/mods-enabled/.
```
The file /etc/freeradius/3.0/sites-enabled/default should look like this
```
server default {
listen {
type = auth

ipaddr = *

#  Port on which to listen.
#  Allowed values are:
#	integer port number (1812)
#	0 means "use /etc/services for the proper port"
port = 0

limit {
      #
      #  Limit the number of simultaneous TCP connections to the socket
      #
      #  The default is 16.
      #  Setting this to 0 means "no limit"
      max_connections = 16

      #  The per-socket "max_requests" option does not exist.

      #
      #  The lifetime, in seconds, of a TCP connection.  After
      #  this lifetime, the connection will be closed.
      #
      #  Setting this to 0 means "forever".
      lifetime = 0

      #
      #  The idle timeout, in seconds, of a TCP connection.
      #  If no packets have been received over the connection for
      #  this time, the connection will be closed.
      #
      #  Setting this to 0 means "no timeout".
      #
      #  We STRONGLY RECOMMEND that you set an idle timeout.
      #
      idle_timeout = 30
}
}
    # if you are not using Radius Token authentication method, please uncomment
    # and set the values for <org_uuid> & <org_radius_api_token>
    # api_token_header = "Authorization: Bearer <org_uuid> <org_radius_api_token>"

    authorize {
        # if you are not using Radius Token authentication method, please uncomment the following
        # update control { &REST-HTTP-Header += "${...api_token_header}" }
        rest
    }

    # this section can be left empty
    authenticate {}

    post-auth {
        # if you are not using Radius Token authentication method, please uncomment the following
        # update control { &REST-HTTP-Header += "${...api_token_header}" }
        rest

        Post-Auth-Type REJECT {
            # if you are not using Radius Token authentication method, please uncomment the following
            # update control { &REST-HTTP-Header += "${....api_token_header}" }
            rest
        }
    }

    accounting {
        # if you are not using Radius Token authentication method, please uncomment the following
        # update control { &REST-HTTP-Header += "${...api_token_header}" }
        rest
    }
}

```
The file /etc/freeradius/3.0/mods-enabled/rest should look like this
```
rest {
        tls {

        }

        connect_uri = "http://127.0.0.1:8000"

        authorize {  
                uri = "${..connect_uri}/api/v1/freeradius/authorize/"
                method = 'post'
                body = 'json'
                data = '{"username": "%{User-Name}", "password": "%{User-Password}"}'
                tls = ${..tls}
        }
        authenticate {
        }
        post-auth {
                uri = "${..connect_uri}/api/v1/freeradius/postauth/"
                method = 'post'
                body = 'json'
                data = '{"username": "%{User-Name}", "password": "%{User-Password}", "reply": "%{reply:Packet-Type}", "called_station_id": "%{Called-Station-ID}", "calling_station_id": "%{Calling-Station-ID}"}'
                tls = ${..tls}
        }

        accounting {
                uri = "${..connect_uri}/api/v1/freeradius/accounting/"
                method = 'post'
                body = 'json'
                data = '{"status_type": "%{Acct-Status-Type}", "session_id": "%{Acct-Session-Id}", "unique_id": "%{Acct-Unique-Session-Id}", "username": "%{User-Name}", "realm": "%{Realm}", "nas_ip_address": "%{NAS-IP-Address}", "nas_port_id": "%{NAS-Port}", "nas_port_type": "%{NAS-Port-Type}", "session_time": "%{Acct-Session-Time}", "authentication": "%{Acct-Authentic}", "input_octets": "%{Acct-Input-Octets}", "output_octets": "%{Acct-Output-Octets}", "called_station_id": "%{Called-Station-Id}", "calling_station_id": "%{Calling-Station-Id}", "terminate_cause": "%{Acct-Terminate-Cause}", "service_type": "%{Service-Type}", "framed_protocol": "%{Framed-Protocol}", "framed_ip_address": "%{Framed-IP-Address}"}'
                tls = ${..tls}
        }


}

```

The file /etc/freeradius/3.0/mods-enabled/sql should look like this

```
sql {
	### Important from here
        dialect = "postgresql"

        driver = "rlm_sql_postgresql"

        postgresql {
                send_application_name = yes
        }

        server = "localhost"
        port = 5432
        login = "openwisp2"
        password = "mysecretpass"

        radius_db = "openwisp2"
        ## to here 

        acct_table1 = "radacct"
        acct_table2 = "radacct"

        postauth_table = "radpostauth"
        authcheck_table = "radcheck"
        groupcheck_table = "radgroupcheck"
        authreply_table = "radreply"
        groupreply_table = "radgroupreply"

        usergroup_table = "radusergroup"

        delete_stale_sessions = yes

        pool {
                start = ${thread[pool].start_servers}

                min = ${thread[pool].min_spare_servers}

                max = ${thread[pool].max_servers}

                spare = ${thread[pool].max_spare_servers}

                uses = 0

                retry_delay = 30

                lifetime = 0

                idle_timeout = 60

        }

        client_table = "nas"

        group_attribute = "SQL-Group"
        $INCLUDE ${modconfdir}/${.:name}/main/${dialect}/queries.conf
}
```

Run command `freeradius -X` and check if you get any errors. Without errors should look like this
```
Listening on auth address * port 1812 bound to server default
Listening on status address 127.0.0.1 port 18121 bound to server status
Listening on proxy address * port 51434
Ready to process requests

```

If successful, you can use the following commands to start/stop freeradius
```
service freeradius restart
# alternatively if you are using systemd
systemctl restart freeradius
```
## Testing authentication and authorization

Login to localhost:8000
1. Go to Radius->Batch User Creation
2. Create a batch of users
3. Go into the batch you created and click on the 'Download User Credentials' to download credential pdf
4. Go to Radius-> Radius Token
5. Create a Radius Token by using one of the batch users
6. Use the same users credentials and run the following command
```
radtest <username> <password> localhost 10 testing123
```
If successful you should get the following result
```
openwisp-deployment# radtest zoh11 ksojnDdQ localhost 10 testing123
Sent Access-Request Id 211 from 0.0.0.0:34300 to 127.0.0.1:1812 length 75
	User-Name = "zoh11"
	User-Password = "ksojnDdQ"
	NAS-IP-Address = 127.0.1.1
	NAS-Port = 10
	Message-Authenticator = 0x00
	Cleartext-Password = "ksojnDdQ"
Received Access-Accept Id 211 from 127.0.0.1:1812 to 127.0.0.1:34300 length 38
	Session-Timeout = 10800
	ChilliSpot-Max-Total-Octets = 3000000000
```
If not, something like this
```
openwisp-deployment# radtest zoh11 ksojnDd1 localhost 10 testing123
Sent Access-Request Id 225 from 0.0.0.0:38993 to 127.0.0.1:1812 length 75
	User-Name = "zoh11"
	User-Password = "ksojnDd1"
	NAS-IP-Address = 127.0.1.1
	NAS-Port = 10
	Message-Authenticator = 0x00
	Cleartext-Password = "ksojnDd1"
Received Access-Reject Id 225 from 127.0.0.1:1812 to 127.0.0.1:38993 length 20
(0) -: Expected Access-Accept got Access-Reject

```

