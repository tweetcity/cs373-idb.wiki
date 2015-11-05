***
Here we will talk about how to setup the project and deploy the website on a Rackspace server.



## 1. Setting up the development environment

1. Run `sudo apt-get install python3 python3-pip` to install dependencies.
2. Run `php3 virtualenv` to ensure we're getting the python3 version.
3. Clone the project with `git clone git@github.com:tweetcity/cs373-idb.git`. Make sure to generate and add an ssh key to Github!
4. Navigate to the project directory: `cd cs373-idb`.
5. Set-up a python virtual environment with `virtualenv my-venv` followed by `source my-venv/bin/activate`.
6. Run `pip3 install Flask` to install the flask web framework for Python 3.4.
7. Run `pip3 install sqlalchemy` to install SQLAlchemy for Python 3.4.
8. Run `pip3 install flask-sqlalchemy` to install the flask extension which integrates SQLAlchemy.
9. Run your local server with `python3 app.py` and go to http://127.0.0.1:5000/ to see your app.

## 2. Creating a Rackspace server

Technically, we should be able to host this website on any server that has python3 installed, but since our Professor required us to host it specifically on Rackspace's server, we worked with what was handed to us. Detailed instructions about how to setup Rackspace's server can be found [here](http://everett-toews.github.io/rackspace-developer-doubleplusgood/presentation/#/server). However, here's a quick overview that will get us up and running in no time:

1. Create a developer account on Rackspace.com. New accounts get $50 credit/month for a year. 
2. Log in to https://mycloud.rackspace.com.
3. Click Create server and choose the Ubuntu 14.04 image. (make sure the region is somewhere in USA)
4. Choose the General Purpose flavor.
5. Add an ssh key.
6. Start the server.

Once the server is created, carry out the following steps:

1. Log into the server with ssh -i .ssh/id_rsa root@my.server.ipv4.address.
2. Run the following commands to secure the server: 

    `$ wget https://raw.githubusercontent.com/everett-toews/rackspace-developer-doubleplusgood/gh-pages/scripts/secure.sh`

    `$ chmod u+x secure.sh`

    `$ ./secure.sh <non-root username>`

3. Log out and log back in as the non-root user.

## 3. Configuring the server with apache and python3

[Flask's guide to setting up apache.](http://flask.pocoo.org/docs/0.10/deploying/mod_wsgi/) Unfortunately, Flask doesn't officially support python3 yet, so we had to figure some of this out on our own.

1. Create a directory /var/www/cs373-idb and clone your repository here.
2. You should not need to run a virtual environment for your rackspace server. Install all of the dependencies from step 1, but don't do it with an virtual environment and sudo install them. Don't run the server using python3 like we did for the development environment.
3. Apache should already be installed run `apt-get install libapache2-mod-wsgi` and activate the module with `sudo a2enmod mod-wsgi`. This is how apache knows it's looking at a Flask application.
4. Create a .wsgi file in your /var/www/cs373-idb directory (NOT THE GIT REPO). The import is done this way because we foolishly named our app with a dash. We are also using __init__.py instead of app.py.
```Python
import sys
import logging
import importlib
logging.basicConfig(stream=sys.stderr)
sys.path.insert(0,"/var/www/cs373-idb")

_app = __import__('cs373-idb')
application = _app.app
application.secret_key = 'Add your secret key'
```
5. Go to /etc/apache2/sites-available and create a file cs373-idb.conf 
```ApacheConf
WSGIPythonPath /var/www/cs373-idb:/usr/local/lib/python3.4/dist-packages
<VirtualHost *:80>
		ServerName <your_domain_name>
		ServerAdmin <your_email>
		WSGIScriptAlias / /var/www/cs373-idb/cs373-idb.wsgi
		<Directory /var/www/cs373-idb/cs373-idb/>
			Order allow,deny
			Allow from all
		</Directory>
		Alias /static /var/www/cs373-idb/cs373-idb/static
		<Directory /var/www/cs373-idb/cs373-idb/static/>
			Order allow,deny
			Allow from all
		</Directory>
		ErrorLog ${APACHE_LOG_DIR}/error.log
		LogLevel warn
		CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
6. Enable your new site with `sudo a2ensite cs372-idb`, delete the default site with `sudo a2dissite default`, and restart apache with `sudo service apache2 restart`

## 4. Registering a domain name

1. Go to [Namecheap](https://www.namecheap.com/) and search for a domain name that you want.
2. Buy the domain name and from the Dashboard you click on the `Manage` button.
3. Navigate to `Advanced DNS` and then find `Host Records` and click on the `Manage` button
4. Delete the two default A records and click on 'Add Record'
5. Choose `A record` and then fill out the form.
6. Host should be either `@` or `www` and the IP address should be the address of your Rackspace server.