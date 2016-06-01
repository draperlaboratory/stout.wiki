Note: The notes below are for installing on a clean Ubuntu 14.04 server.

# Our Site Structure:
    ~/
        |- sites
            |- vtv
                |- source
                |- virtualenv

# Required Packages
We need Python 2.7, Django, Mysql, Nginx, Gunicorn, Mongodb, R, Python virtual environment.

    $ sudo apt-get update
    $ sudo apt-get upgrade
    $ sudo apt-get install git
    $ sudo apt-get install nginx
    $ sudo apt-get install mysql-server

You also need to install the following for the python packages

    $ sudo apt-get install build-essential libmysqlclient-dev libssl-dev libffi-dev python-dev

Maybe this one too:

    $ sudo apt-get install openssl

# The Django Section

Python should be the latest release of version 2, not version 3. 

## Install and Create Virtualenv

Install

    $ sudo apt-get install python-virtualenv`

Setup

    $ sudo virtualenv ~/sites/vtv/virtualenv`

Activate

    $ source ~/sites/vtv/virtualenv/bin/activate

### Get all the packages

    $ pip install --upgrade pip
    $ pip install --upgrade setuptools

On the old server, get into the virtual environment and do

    $ pip freeze > requirements.txt

If you inspect requirements.txt, you should see the following packages:
    cffi==1.6.0
    cryptography==1.3.1
    Django==1.7
    django-axes==1.5.0
    django-custom-user==0.6
    django-extensions==1.6.1
    elasticsearch==1.6.0
    enum34==1.1.4
    gunicorn==19.3.0
    idna==2.1
    ipaddress==1.0.16
    MySQL-python==1.2.5
    ndg-httpsclient==0.4.0
    numpy==1.11.0
    pandas==0.18.0
    psycopg2==2.6.1
    pyasn1==0.1.9
    pycparser==2.14
    pycrypto==2.6.1
    pymongo==3.2.2
    pyOpenSSL==16.0.0
    python-dateutil==2.5.3
    pytz==2015.6
    requests==2.9.1
    simplejson==3.8.2
    six==1.10.0
    Twisted==16.1.1
    urllib3==1.10.4
    zope.interface==4.1.3

On the new server

You may want to first change owner of the virtualenv directory so that you don't have to run sudo all the time:

    $ sudo chown -hR ubuntu:ubuntu ~/sites/vtv/virtualenv

Install the python packages

    $ pip install -r ~/sites/vtv/requirements.txt

### Test with Django project

First, create database with user on MySQL

    $ mysql -u root -p
    mysql> CREATE DATABASE xdatadb;
    mysql> CREATE USER xdatauser@localhost IDENTIFIED BY 'YourPassword';
    mysql> GRANT ALL PRIVILEGES ON xdatadb.* TO xdatauser@localhost;
    mysql> FLUSH PRIVILEGES;`

First, test Django and nginx by creating the skeleton xdata project:

    $ cd ~/sites/vtv
    $ mkdir stout && cd $_
    $ django-admin.py startproject xdata .
    $ vim xdata/settings.py

Edit database information:

    DATABASES = {
    'default': {
             'ENGINE': 'django.db.backends.mysql',
             'NAME': 'xdatadb',
             'USER': 'xdatauser',
             'PASSWORD': 'Your Password',
             'HOST': 'localhost', #'127.0.0.1',   # Or an IP Address that your DB is hosted on
             'PORT': '3306',
        }
    }

Add STATIC_ROOT information

    STATIC_ROOT = os.path.join(BASE_DIR, "static/")

Migrate the initial database schema to our MySQL database:

    $ ./manage.py makemigrations
    $ ./manage.py migrate

Create an admin user:

    $ ./manage.py createsuperuser

You will be prompt with choosing username, email address, and password.

Collect static content:

    $ ./manage.py collectstatic

Set up NGINX:

    $ sudo vim /etc/nginx/sites-available/stout

Make sure the content is as follows:

    server {
        listen 80;
        server_name your_server_domain_or_IP;
    
        location /static/ {
            root /home/ubuntu/sites/vtv/stout;
        }

        location / {
            proxy_pass http://127.0.0.1:8000;
        }
    }

Enable the file by linking it to the sites-enabled directory:

    $ sudo rm /etc/nginx/sites-enabled/*
    $ sudo ln -s /etc/nginx/sites-available/stout /etc/nginx/sites-enabled

Test Nginx configuration for syntax errors:

    $ sudo nginx -t

Restart Nginx:

    $ sudo service nginx restart

Now back to the Django directory and run server:

    $ cd ~/sites/vtv/stout/
    $ ./manage.py runserver 0.0.0.0:8000

Now if you open a browser and view http://your_server_domain_or_IP, you should see the Django site. If you view http://your_server_domain_or_IP/admin, you should be able to log in with admin user and password.

Test with Gunicorn:

    $ gunicorn --bind 0.0.0.0:8000 xdata.wsgi:application

You should see the same things in the browser.

Create Gunicorn Upstart File:

    $ sudo vim /etc/init/gunicorn.conf

Make sure your file has the following content:

    description "Gunicorn server for stout"

    start on net-device-up
    stop on shutdown

    respawn

    setuid ubuntu
    chdir /home/ubuntu/sites/vtv/stout

    exec ../virtualenv/bin/gunicorn xdata.wsgi

## Configure the STOUT Django project:

    $ cd ~/sites/vtv/stout
    $ git init
    $ git add .
    $ git commit -a -m"Initial Commit from fresh Django project"
    $ git remote add origin https://github.com/draperlaboratory/stout.git
    $ git pull origin
    $ git checkout -b testing origin/testing

Create a secret.py file in ~/sites/vtv/stout, which should look like:

    MY_EMAIL_PASSWORD ='Your_Email_Password'
    ADMIN_EMAILS = (('Admin', 'admin@xdataonline.com'))
    MY_SECRET_KEY = 'This_is_generated_when_Django_admin_startproject'
    MY_DB_PWD = 'Your_Database_Password'
    MY_ALE_URL = 'For_use_with_UserAle_Should_be_current_server_domain_or_IP'

Now we can run

    $ python manage.py migrate # for setting up the database
    $ python manage.py collectstatic # for generating the css and js files

To make our life easier, we can also create an update script:

    $ cd ~sites/vtv/
    $ vim update

Put in the following content:

    #!/bin/bash
    sudo service nginx restart
    sudo service gunicorn restart

Make it executable:

    $ chmod a+x update

Run the update script to restart the web services:

    $ ./update

Now you should see the STOUT Django site, yay!!!

# The SurveyMongo Section

## Install and run Mongodb

Install

    $ sudo apt-get install mongodb

Mongodb should automatically run even on server reboot. If not, Run

    $ sudo service mongod restart                                                                                                                                       

## Install and Run SurveyMongo

Get the SurveyMongo code from Github

    $ cd ~
    $ mkdir smbitBucket && cd $_
    $ git clone https://github.com/draperlaboratory/SurveyMongo.git
    $ cd SurveyMongo
    $ git checkout -b bitbucket origin/bitbucket

Also create two more directories in SurveyMongo

    $ cd ~/smbitBucket/SurveyMongo
    $ mkdir configs # for holding data config files
    $ mkdir reports # for storing row MasterAnswerTable data

In the configs directory, make sure you put in your experiment config files like 
    MOT_ConfigFile.csv
    MOT_TimeConfig.csv

Since SurveyMongo pulls data from Survey Monkey, we need to create a file to store the API key:

    $ cd ~/smbitBucket/SurveyMongo
    $ vim private_key.txt

The file should contain the following:

    {"Authorization": "auth_info_from_survey_monkey", "Content-Type": "application/json" }
    {"api_key": "api_key_from_survey_monkey" }

Use the same virtual environment as STOUT. Edit ~/sites/vtv/stout/op_tasks/surveyMongoUpdate.sh to make sure that

    venvPath=$rootDIR/sites/vtv/virtualenv

Let's make sure we can build the database:

    $ cd ~/smbitBucket/SurveyMongo    
    $ source ~/sites/vtv/virtualenv/bin/activate
    $ python surveymongo_build_db.py --name MOT --rebuild

Note that MOT is the experiment name. Please replace with your own experiment name.

# The SCOtCH Section

Install R and the rjson library

    $ sudo apt-get install r-base-core
    $ sudo apt-get install r-cran-rjson

Get SCOtCH from Github

    $ cd ~
    $ git clone https://github.com/draperlaboratory/SCOtCH.git

Currently, we are using the SCO+CH-stout branch

    $ cd SCOtCH
    $ git fetch origin
    $ git checkout -b SCO+CH-stout origin/SCO+CH-stout

In order for SCOtCH to run, we need reference files like codebook.items.csv and codebook.scales.csv. For the 2015_xdata_online experiment, we also need xdatatimelog.csv from the old server. Prepare these files and place them in the SCOtCH folder.

# The User Ale Section

## Get dependencies:

Refer to the User-Ale [installation script](https://github.com/draperlaboratory/user-ale/blob/master/demo/dashboard/scripts/install.sh).

Install openjdk

    $ sudo -E apt-get update
    $ sudo apt-get -y install openjdk-7-jdk

Install Elasticsearch

    $ wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add - 
    $ echo "deb http://packages.elastic.co/elasticsearch/2.x/debian stable main" | sudo tee -a /etc/apt/sources.list.d/elasticsearch-2.x.list 
    $ sudo -E apt-get update 
    $ sudo -E apt-get -y install elasticsearch

Install Logstash

    $ echo "deb http://packages.elastic.co/logstash/2.2/debian stable main" | sudo tee -a /etc/apt/sources.list.d/logstash-2.2.x.list
    $ sudo -E apt-get update
    $ sudo -E apt-get -y install logstash

Install Kibana

    $ echo "deb http://packages.elastic.co/kibana/4.5/debian stable main" | sudo tee -a /etc/apt/sources.list.d/kibana-4.5.x.list
    $ sudo -E apt-get update
    $ sudo -E apt-get -y install kibana

Create log directory to store send_logs

    $ sudo mkdir /var/log/xdata
    $ sudo touch /var/log/xdata/xdata.log
    $ sudo touch /var/log/xdata/xdata-v2.log
    $ sudo touch /var/log/xdata/xdata-v3.log
    $ sudo touch /var/log/xdata/xdata-error.log

## Configure Nginx

Edit the Nginx config file 

    $ sudo vim /etc/nginx/sites-enabled/stout

Contents should be like:

        # Redirect any non-HTTP traffic to HTTPS
        server {
            listen         80;
            server_name    stout-vtv.dsra.io;
            return         301 https://$server_name$request_uri;
        }

        server {
            listen   443;
            server_name stout-vtv.dsra.io 54.165.25.19;
            ssl    on;
            ssl_certificate    /home/ubuntu/certs/stout.dsra.io.bundle.crt;
            ssl_certificate_key    /home/ubuntu/certs/dsra.io.key;

            root /home/ubuntu/sites/vtv/static;

            location /static {
                alias /home/ubuntu/sites/vtv/static;
            }

            location ~ (/app/kibana|/bundles/|/kibana4|/status|/plugins|/elasticsearch) {
                proxy_pass http://localhost:5601;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
                proxy_set_header Host $host;
                rewrite /kibana4/(.*)$ /$1 break;

                # HTTP Basic Auth
                auth_basic "Restricted Access";
                auth_basic_user_file /etc/nginx/conf.d/xdata.htpasswd;
            }

            location /send_log {
                # Proxy pass to the logging interface
                proxy_pass http://localhost:5050/send_log;
            }

            location /test {
                # Proxy pass to the log testing interface
                proxy_pass http://localhost:8080/test;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
                proxy_set_header Host $host;
            }

            location / {
                proxy_pass http://127.0.0.1:8000;
            }

        }

Create the directory for SSL certificates:

    $ mkdir ~/certs && cd $_

Make sure to place the SSL certificates in here.

Also create password protection for kibana:

    $ sudo apt-get install apache2-utils
    $ sudo htpasswd -c /etc/nginx/conf.d/xdata.htpasswd xdataadmin

You will be asked to set password.

Now we can restart the web server:

    $ cd ~/sites/vtv
    $ ./update

## Install User Ale

    $ cd ~/sites/vtv/stout/static
    $ mkdir test-ale && cd $_
    $ mkdir -p client
    $ mkdir -p server
    $ mkdir -p conf

Get the code from Github

    $ cd ~/
    $ git clone https://github.com/draperlaboratory/user-ale.git

Copy from user-ale to test-ale

    $ cp -r user-ale/demo/client/* sites/vtv/stout/static/test-ale/client/
    $ cp user-ale/demo/dashboard/files/twisted_app.py sites/vtv/stout/static/test-ale/server/
    $ cp user-ale/demo/dashboard/files/config/xdata.conf sites/vtv/stout/static/test-ale/conf/

Note: The code on Github needs a lot of manual tweeking. Might just grab from production server until Github is updated.

Make sure to start elastic search and kibana:

    $ sudo service elasticsearch restart
    $ sudo service kibana restart

Run server twist script

    $ sudo -E /home/ubuntu/sites/vtv/virtualenv/bin/twistd -y /home/ubuntu/sites/vtv/stout/static/test-ale/server/twisted_app.py

Start logstash

    $ /opt/logstash/bin/logstash -f /home/ubuntu/sites/vtv/stout/static/test-ale/conf/xdata.conf

Now if you perform tasks on the webiste, you should see logs in the logstash terminal.

# Test Survey Mongo and SCOtCH

    $ cd /home/ubuntu/sites/vtv/stout
    $ touch op_tasks/SM_LOCK
    $ ./op_tasks/surveyMongoUpdate.sh 'MOT' '2015_public_xdataonline'

You should see Mot_mat.csv in ~/smbitBucket/SurveyMongo/reports. You should also see MasterAnswerTable.csv in ~/SCOtCH.






