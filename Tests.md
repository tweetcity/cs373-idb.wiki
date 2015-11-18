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
  * Query for all tweets and all hashtags and get the number of each in the database. Create a test tweet object and a test hashtag object. Append the tweet object to the tweets attribute of the hashtag. Add the hashtag to the database. Query the database for the newly added hashtag and the newly added tweet. Confirm that both are returned and that each contains a reference to the other.  
* readability
  * Create a test tweet object and a test hashtag object. Append the tweet to the tweets attribute of the hashtag. Add the hashtag object to the database. Query for each object in the database and confirm they were added with the correct attributes. 
* delete
  * Add a test hashtag object and a test tweet object to the database. Query for each new object and confirm they were added. Delete the tweet object. Query for each object again and confirm only the tweet was deleted. Delete the hashtag and confirm its successful deletion. Add two new objects to the database again and delete them individually again, this time in reverse order. (This tests to make sure that deleting one does not delete the other because of the list of references). 

### Hashtag-to-Location Association table (many to many)
* writability
  * Query for all locations and all hashtags and get the number of each in the database. Create a test location object and a test hashtag object. Append the hashtag object to the hashtags attribute of the location. Add the location to the database. Query the database for the newly added hashtag and city. Confirm that both are returned and that each contains a reference to the other. 
* readability
  * Create a test location object and a test hashtag object. Append the hashtag to the tweets attribute of the location object. Add the location object to the database. Query for each object in the database and confirm they were added with the correct attributes.
* delete
  * Add a test hashtag and location object to the database. Query for each new object and confirm they were added. Delete the location object. Query for each object again and confirm only the location was deleted. Delete the hashtag and confirm its successful deletion. Add two new objects to the database again and delete them individually again, this time in reverse order. (This tests to make sure that deleting one does not delete the other because of the list of references). 

### Tweet-to-Location (one to many)
* writability
  * Query for all tweets and locations and get the current number of each in the database. Create a test location object and add it to the database. Query for the location to get its id. Create a new tweet object (using the id of the newly added city). Append the tweet to the locations tweets attribute and confirm it was successful. Query all tweets and locations again and confirm that both objects were successfully added and contain references to each other.
* readability
  * Create a new location and location object and append the tweet to the city's tweets attribute. Query for each object and confirm they were added with the correct attributes.
* delete
  * Create a test location and tweet object and append the tweet appropriately to the location. Add them to the database. Delete the location and confirm only it was deleted. Then delete the tweet and again confirm. Add two new objects and repeat the process, deleting in reverse order. (This tests to make sure that deleting one does not delete the other because of the list of references).

### API Tests
The three resources (locations, tweets, hashtags) can be queried for through our API. The tests for each resource are very similar, with one test for each calling the API for all of the objects of that resource (and confirming correct data for a chosen few of the objects) and another test for each calling the API for a single object of that resource (and again confirming that correct data is returned).

# Possible features in the future
We would like to have test cases that check the front-end part of the website. Our ultimate goal is to run the tests on demand (and execute them on the server) whenever a user visits the tweetcity.me/tests webpage.