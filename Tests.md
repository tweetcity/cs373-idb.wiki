## Unit tests of the models
Unit tests for our models can be found in [tests.py](https://github.com/tweetcity/cs373-idb/blob/master/tests.py). These tests utilize Python's unittest framework, which enables us to write automated tests in an object oriented way. Our database is live now, and the unit tests can directly be run from the website.

### Setting up the database
* connectivity
  * Set up and connect to test database (not a test).
* disconnectivity
  * Tear down and disconnect from test database (not a test).

### Tweet models  
* writability
  * Get the number of tweets currently in the database. Create a test tweet object and add it to the database. Query the tweets in the database again to confirm that the tweet object was successfully added.
* readability
  * Create a test tweet object and add it to the database. Query for all the tweets and check to see if the new tweet object is present.
* attribute readability
  * Add a new test tweet object to the database. Query for it and confirm that it has the correct attributes.
* delete
  * Create a test tweet object and add it to the database. Confirm that a query for this tweet returns a tweet. Then delete the tweet from the database, query for it again, and confirm that nothing is returned. 

### Hashtags models  
* writability
  * Query for all of the hashtags in the database to get the number currently saved. Create a test hashtag object and add it to the database. Again query for all the hashtag objects and confirm that the new hashtag has been added.
* readability
  * Add a new hashtag object to the database and then query for all hashtags. Confirm that the new hashtag object is among those returned. 
* attribute readability
  * Create a test hashtag object and add it to the database. Query for the hashtag and confirm that it has the correct attributes.
* delete
  * Create a new hashtag object and add it to the database. Confirm that a query for this hashtag returns it. Then delete the hashtag and query for it again. Confirm that nothing is returned.

### Locations models  
* writability
  * Query for all of the locations (cities) in the database to get the number currently stored. Create a test location object and add it to the database. Again query for all cities and confirm that a new location has been added.
* readability
  * Create a new test location and add it to the database. Query for all cities in the database and confirm that the newly added city is contained among them.
* attribute readability 
  * Add a new city to the database and query for it. Confirm that it has the correct attributes.
* delete
  * Add a test location object to the database. Query for the object and confirm the query returns it. Delete the city from the database and query for it again. Confirm that this time nothing is returned.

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