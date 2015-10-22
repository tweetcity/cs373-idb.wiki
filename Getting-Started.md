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

    `* wget https://raw.githubusercontent.com/everett-toews/rackspace-developer-doubleplusgood/gh-pages/scripts/secure.sh`

    `* chmod u+x secure.sh`

    `* ./secure.sh <non-root username>`

3. Log out and log back in as the non-root user.