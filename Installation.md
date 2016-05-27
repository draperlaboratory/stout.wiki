Note: The notes below are for installing on a clean Ubuntu 14.04 server.

# Our Site Structure:
~/

|- sites

    |- vtv

        |- source

        |- virtualenv


# Required Packages
Python 2.7
Django - We will have to see whether we need to install a new one or simply pull from Github
Mysql
Nginx
Gunicorn
Mongodb
R

Also need to install Python virtual environment.

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install mysql-server`

`sudo apt-get install build-essential libssl-dev libffi-dev python-dev`

For the MySQL python package

`sudo apt-get install libmysqlclient-dev`

For pandas python package

`sudo apt-get install python-dev`

For CFFI

`sudo apt-get install libffi-dev`

For cryptography

`sudo apt-get install openssl`

## The Python Section

Python should be the latest release of version 2, not version 3. 

### Install and Create Virtualenv

Install

`sudo apt-get install python-virtualenv`

Setup

`sudo virtualenv ~/sites/vtv/virtualenv`

Activate

source ~/sites/vtv/virtualenv/bin/activate

### Get all the packages

pip install --upgrade pip

pip install --upgrade setuptools

On the old server, get into the virtual environment and do

pip freeze > requirements.txt

On the new server

You may want to first change owner of the virtualenv directory so that you don't have to run sudo all the time:

sudo chown -r ~/sites/vtv/virtualenv

Install the python packages

pip install -r ~/sites/vtv/requirements.txt



