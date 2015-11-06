## Unit tests of the models
Unit tests for our models can be found in [tests.py](https://github.com/tweetcity/cs373-idb/blob/master/tests.py). These tests utilize Python's unittest framework, which enables us to write automated tests in an object oriented way. Our database is live now, and the unit tests can directly be run from the website.

### Setting up the database
* connectivity
* disconnectivity

### Tweet models  
* writability  
* readability  
* attribute readability  
* delete  

### Hashtags models  
* writability  
* readability  
* attribute readability  
* delete  

### Locations models  
* writability  
* readability  
* attribute readability  
* delete

### Hashtag-to-Tweet Association table (many to many)
* writability  
* readability  
* delete

### Hashtag-to-Location Association table (many to many)
* writability  
* readability  
* delete

### Tweet-to-Location (one to many)
* writability  
* readability  
* delete  

# Possible features in the future
Once we implement the API, we will be adding test cases to check the functionality and robustness of our API calls. Furthermore, we will have test cases that check the front-end part of the website. Our ultimate goal is to run the tests on demand (and execute them on the server) whenever a user visits the tweetcity.me/tests webpage.