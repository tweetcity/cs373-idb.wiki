***
Here we will talk about how to setup the project and deploy the website on a Rackspace server.

## 1. Creating a Rackspace server

Technically, we should be able to host this website on any server that has python3 installed, but since our Professor required us to host it specifically on Rackspace's server, therefore we worked with what was handed to us. Detailed instructions about how to setup Rackspace's server can be found [here](http://everett-toews.github.io/rackspace-developer-doubleplusgood/presentation/#/server). However, here's a quick overview that will get us up and running in no time:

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

## 2. Setting up the project environment

1. Run `sudo apt-get install screen python3 python3-pip python-virtualenv` to install dependencies.
2. Clone the project with `git clone git@github.com:tweetcity/cs373-idb.git`. Make sure to generate and add an ssh key to Github!
3. Navigate to the project directory: `cd cs373-idb`.
4. Set-up a python virtual environment with `virtualenv my-venv` followed by `source my-venv/bin/activate`.
5. Run `pip3 install flask` to install the flask web framework for Python 3.4.

## 3. Registering a domain name

1. Go to [Namecheap](https://www.namecheap.com/) and search for a domain name that you want.
2. Buy the domain name and from the Dashboard you click on the `Manage` button.
3. Navigate to `Advanced DNS` and then find `Host Records` and click on the `Manage` button
4. Delete the two default A records and click on 'Add Record'
5. Choose `A record` and then fill out the form.
6. Host should be either `@` or `www` and the IP address should be the address of your Rackspace server.