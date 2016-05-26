Note: This is a primitive installation manual that requires polishing.
DO NOT DISCLOSE UNTIL ALL PASSWORDS ARE REMOVED!!!

This page exist because our server instances were clones from previous servers. These notes will be gone after we have instructions for installing on new server.

ssh -i /etc/ssh/xdata/stout2.pem ubuntu@stout-test.dsra.io

=== Fetch Code from Github ===

1. STOUT 

$ cd ~/sites/testing/source
$ git status 

This shows that xdata/settings.py was modified. I saved a local copy of the file and will replace back later.

$ git remote -v

This shows that the origin is pointing to the bitbucket reop. Thus I added the github repo by

$ git remote add github https://github.com/draperlaboratory/stout.git
$ git fetch github
$ git checkout -b github/testing github/testing

Now you should be on the github/testing branch, and all the changes for Mechanical Turk should be there.

You can also do $ git log to check the commit history. As of Friday (4/22) afternoon, the most recent commit is

commit fcf7f94feecae555a63637fccdc36970a3d0e749
Author: Ubuntu <ubuntu@ip-172-31-38-3.ec2.internal>
Date:   Thu Apr 21 23:09:16 2016 +0000

    adding more sm update requests

Last, edit xdata/settings.py and make sure that

	DEBUG = False
	TEMPLATE_DEBUG = False

	INSTALLED_APPS = (
	    'django.contrib.admin',
	    'django.contrib.auth',
	    'django.contrib.contenttypes',
	    'django.contrib.sessions',
	    'django.contrib.messages',
	    'django.contrib.staticfiles',
	    'django.contrib.sites',
	    'custom_user',
	    'op_tasks',
	    'exp_portal',
	    'developer',
	    'uploads',
	    'axes',  # Throttling capabilities
	    'django_extensions',
	)

	ALE_URL = 'http://127.0.0.1'

2. stout-secrets

Clone this at the same level with the source directory and manually copy it into source

$ cd ~/sites/testing
$ git clone https://github.com/draperlaboratory/stout-secrets.git
$ cp -f stout-secrets/secret.py source/

3. SurveyMongo

SurveyMongo did not exist when initially cloned from the production server. The location of SurveyMongo on the dev server is

~/smbitBucket/SurveyMongo (ignore the old one at ~/SurveyMongo)

Another directory to note is

~/smbitBucket/venv

This is the virtual environment important for running SurveyMongo

Now let's get the code from Github
$ cd ~
$ mkdir smbitBucket
$ cd smbitBucket
$ git clone https://github.com/draperlaboratory/SurveyMongo.git
$ cd SurveyMongo
$ git checkout -b bitbucket origin/bitbucket

Now you should see files like surveymongo_build_mat.py, and the most recent commit should be no older than

commit 33bf99596cee06baf09f480c40858da1d876f601
Author: Ubuntu <ubuntu@ip-172-31-38-3.ec2.internal>
Date:   Thu Apr 21 22:27:15 2016 +0000

    adding stout metadata

Last, copy over ~/smBitbucket/SurveryMongo/private_key.txt from dev server to test server

4. SCOtCH

SCOtCH did not exist when initially cloned from the production server, so we need to 

$ cd ~
$ git clone https://github.com/draperlaboratory/SCOtCH.git

Now you should see the SCOtCH directory under the home directory.

We also need to manually upload the code book csv files to the SCOtCH directory. 

scp -i /etc/ssh/xdata/stout2.pem codebook.*.csv ubuntu@stout-test.dsra.io:/home/ubuntu/SCOtCH/

Now you should see the following files on the server:

~/SCOtCH/codebook.items.csv
~/SCOtCH/codebook.scales.csv

=== Setup nginx configuration ===

On the dev server, examine

/etc/nginx/sites-enabled/stout

You will see that this is a simlink to 

/etc/nginx/sites-available/stout_dev

Download the stout_dev file, rename to stout_test and make the following changes:
	change server_name to stout-test.dsra
	change the server IP address to 54.165.147.44
	change root and static directory to be /home/ubuntu/sites/testing/static
	(Note that eventually we want the root directory to be /home/ubuntu/sites/stout/static, but this will be future work)

Now on the test server,

upload stout_test to 

/etc/nginx/sites-available/stout_test
(You may need to first upload it somewhere in /home and then sudo copy to /etc.)

remove the link at 

/etc/nginx/sites-enabled/stout

and re-creat it to point to the stout_test file

$ cd /etc/nginx/sites-enabled
$ sudo rm stout
$ sudo ln -s /etc/nginx/sites-available/stout_test stout

=== Virtual Envirnment ===

Start the virtual environment and try to run manage.py

$ source ~/sites/testing/virtualenv/bin/activate
$ cd ~/sites/testing/source
$ python manage.py

Most likely, the first thing is to update pip

$ pip install --upgrade pip

When I tried it, the missing packages are 
	custom_user
		pip install django-custom-user
	django_extensions
		pip install django-extensions

After the package errors are gone, run

$ python manage.py runserver

If you run into the following error:

Django version 1.7, using settings 'xdata.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
Error: That port is already in use.

Try to stop gunicorn-stout and nginx

$ sudo service nginx stop
$ sudo service gunicorn-stout stop

After successfully runserver, make sure to start the service

$ python manage.py runserver # this is just a test, no real effect
$ sudo service nginx start # this and gunicorn are the actual servers
$ sudo service gunicorn-stout start

At this point, the console may indicate that we need to run

$ python manage.py migrate

You will most likely see a lot of error. One solution is to drop the database, import from dev server, then migrate.

$ mysql -u xdatauser -p"Dr@perUs3r!"
mysql> DROP DATABASE xdatadb;
mysql> CREATE DATABASE xdatadb;

However, our current user, xdatauser does not have the priviledge to drop db or table. 
See the Database section for fix.

After drop/create xdatadb and run migrate, import the last sql snapshot.

$ cd ~/dbBackups/
$ mysql -u xdatauser -p"Dr@perUs3r!" xdatadb < LiveDB_20160421.sql

Go into the Django folder and update gunicorn-stout and nginx services
$ cd ~/sites/testing/
$ ./update

Now if you visit https://stout-test.dsra.io/
ERROR: Server Error (500) 

Migrate also gives the following errors after I migrate database.
You have unapplied migrations; your app may not work properly until they are applied.
Run 'python manage.py migrate' to apply them.

If I try to run 'python manage.py migrate', a bunch of errors appear again. Infinite loop ... ...

Apparently, the server was not working becuase pandas is missing, too.

An easier way to do this is to use requirements.txt list, this was in the top level git repo of stout.

$ pip freeze > requirements.txt # this generates the list packages in the virtual environment  
$ pip install -r requirements.txt # the new server should take the list and intall in the virtual environment

gunicorn was also not pointing to the correct virtual envionment
pointed /etc/init/gunicorn.conf at the stout virtual environment
this means to comment out the old line and add
exec ../virtualenv/bin/gunicorn xdata.wsql
Read more about Confluence STOUT Deployment -> Important Directories and Files.
The other important place is /var/log/upstart where gunicorn stores logs.
gunicorn-stout.log has all the printouts (log) from Stout. like the R script errors.

Make sure to run this, otherwise CSS won't work!!!!!!
$ ran ./manage.py collectstatic

=== Migration ===

TODO: take notes on this
Fixed in JIRA 656 comment

It's better to work on database while ngnix and gunicorn are not running

After migration is fixed, restart nginx and gunicorn


=== Database ===
On our current user, xdatauser does not have the priviledge to drop db or table. 

$ mysql -u xdatauser -p"Dr@perUs3r!"
mysql> show grants;
+------------------------------------------------------------------------------------------------------+
| Grants for xdatauser@localhost                                                                       |
+------------------------------------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO 'xdatauser'@'localhost' IDENTIFIED BY PASSWORD <secret>                        |
| GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, INDEX, ALTER ON `xdatadb`.* TO 'xdatauser'@'localhost' |
+------------------------------------------------------------------------------------------------------+
2 rows in set (0.00 sec)

We need to access mysql as root. The first thing was to reset password. I mostly followed this post:

https://help.ubuntu.com/community/MysqlPasswordReset

I reinstalled mysql by
sudo apt-get --purge remove mysql-server mysql-common mysql-client
sudo apt-get install mysql-server mysql-common mysql-client

This didn't work in that it didn't let me log in as root with whatever password I set.

After that, I did

$ sudo service mysql stop
$ sudo mysqld_safe --skip-grant-tables

Now log into a different terminal, and I could log in as root in safe mode without password.
I found that the problem was that the host on root is ::1, so I reset the host and password for root (also for xdataadmin, even though it was a useless account).

$ mysql -u root
mysql> SELECT user, host FROM mysql.user;
+------------------+-----------+
| user             | host      |
+------------------+-----------+
| root             | ::1       |
| charles          | localhost |
| debian-sys-maint | localhost |
| xdataadmin       | localhost |
| xdatauser        | localhost |
+------------------+-----------+
5 rows in set (0.01 sec)

update mysql.user set host='localhost' where user='root';

mysql> SELECT user, host FROM mysql.user;
+------------------+-----------+
| user             | host      |
+------------------+-----------+
| charles          | localhost |
| debian-sys-maint | localhost |
| root             | localhost |
| xdataadmin       | localhost |
| xdatauser        | localhost |
+------------------+-----------+
5 rows in set (0.00 sec)

> UPDATE mysql.user SET Password=PASSWORD('Dr@perAdm1n!') WHERE User='root';
> UPDATE mysql.user SET Password=PASSWORD('Dr@perAdm1n!') WHERE User='xdataadmin';
> quit;

Now exit mysql terminal, exit safe mode by Ctrl+C, check ps -ef to make sure no mysql process is running, and start mysql service again.
We will grant all access to xdatauser on xdatadb

$ sudo service mysql restart
$ mysql -u root -p"Dr@perAdm1n!"
mysql> revoke all privileges on xdatadb.* from 'xdatauser'@'localhost';
mysql> GRANT ALL ON xdatadb.* TO 'xdatauser'@'localhost';
mysql> FLUSH PRIVILEGES;

Now log out of root and log in as xdatauser

$ mysql -u xdatauser -p"Dr@perUs3r!"
mysql> DROP DATABASE xdatadb;
mysql> CREATE DATABASE xdatadb;



=== SurveyMongo ===

checking gunicorn-stout log ... survemongo failed to run

$ pip install (pymongo, requests, # these should all be in requiremtns.txt

MongoDB was not installed
$ sudo apt-get install mongodb

mkdir configs, mkdir reports in SurveyMongo
because these directories were important but not checked in to git repo
maybe write a script to creat them? or check in empty folders in github

Get correct SM config files from dev server
in ~/smBitbucket/SurveyMongo/config
MOT_ConfigFile.csv, MOT_TimeConfig.csv
These are experiment specific files, so they cannot be checked into Github.

changed surveyMongoUpdate.sh to source the virtualenv activate script

venvPath=${rootDIR}/sites/testing/virtualenv

before the loop, 

source $venvPath/bin/activate

this is updated and checked into Github now.

Build Database:
$ python surveymongo_build_db.py --name MOT --rebuild

TODO: add instruction to test build mat file...

Actually, go to stout site, open task list, it will run SurveryMongo.
This is overkill, and will be made more efficient after we run more experiments.


=== SCOtCH ===

R was not installed
$ sudo apt-get install r-base-core

TODO: fix subscript out of bound issue.
