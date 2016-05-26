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

## The Python Section

Python should be the latest release of version 2, not version 3. 

### Install and Create Virtualenv

`sudo apt-get install python-virtualenv`

`sudo virtualenv ~/sites/vtv/virtualenv`

### Get all the packages

On the old server, get into the virtual environment and do

pip freeze > requirements.txt