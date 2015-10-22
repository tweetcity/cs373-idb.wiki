# RESTful API

To document our RESTful API we used Apiary. Apiary allows you to create documentation for APIs very easily.
 
[View Apiary documentation](http://docs.tweetcity.apiary.io)

###Tweets
You can get all tweets or just an individual one.

* View all Tweets
    `\tweets\ [GET]` This request will list all of the tweets.

* View an individual Tweet
    `\tweet\{tweet_id} [GET]` This request returns the information of an individual tweet found by it's unique tweet id.

###Hashtags
You can get all hashtags or just an individual one.

* View all Hashtags
    `\hashtags\ [GET]` This request will list all of the hashtags.

* View an individual Hashtag
    `\hashtag\{hashtag_id} [GET]` This request returns the information of an individual hashtag found by it's unique hashtag id.

###Locations
You can get all locations or just an individual one.

* View all Locations
    `\locations\ [GET]` This request will list all of the locations.

* View an individual Location
    `\location\{location_id} [GET]` This request returns the information of an individual location found by it's unique location id.


# DB Models

###UML Diagram
![](http://yuml.me/19fd2fbf)