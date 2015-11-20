# DB Models

###UML Diagram
![](http://yuml.me/19fd2fbf)

# SQLAlchemy Models
####Tweets
The Tweet model stores the content, creator, and metadata of tweets mined from Twitter. 
    
    class Tweet(Base):
	
        __tablename__ = 'tweet'
        id = Column(Integer, primary_key=True)
        # Check length of this field
        twitter_tweet_id = Column(String(50))
        text = Column(String(140))
        user = Column(String(80))
        url = Column(String(80), unique=True)
        date_time = Column(DateTime)
        longitude = Column(Float)
        latitude = Column(Float)
	
        # foreign key for one-to-many relationship with Location.
        # backref so locations can access tweets associated with them.
        location_id = Column(Integer)
        city_id = Column(Integer, ForeignKey("city.id"))  

'id' is the id for the tweet in our database.  
'twitter_tweet_id' is the id given by Twitter for a tweet.  
'text' is the content of the tweet, including unicode for emoji and hashtags.  
'user' is the twitter user name.  
'date_time' is the post time of the tweet.  
'longitude' and 'latitude' are the coordinates of the device that posted this tweet.  
'location_id' is the location id that twitter uses.  
'city_id' is the id (foreign key) of the Location where the tweet was tweeted.   
	
Tweet has a many-to-many relationship with Hashtag. It also has a one-to-many relationship with Location (one Location to many Tweets).
	
The relationship with Location includes a backref so that Locations have access to tweets associated with them. It is implemented in Location.
####Hashtags
The Hashtag model stores individual, unique hashtags (two hashtags that are identical but different in capitalization are not considered unique). 
    
    class Hashtag(Base):
	
        __tablename__ = 'hashtag'
        id = Column(Integer, primary_key=True)
        text = Column(String(140), unique=True)
        url = Column(String(80), unique=True)

        tweets = relationship("Tweet", secondary=hashtag_tweet_table, backref="hashtag")

Hashtag has a many-to-many relationship with both Tweet and Location.

'id' is the id for hashtag in our database.  
'text' is the content of the hashtag including the pound sign.  
'url' links to the unique hashtag url on twitter.  
####Locations
The Locations model stores the cities (and with them their states or countries) from which we have gathered individual tweets.
    
    class Location(Base):
	
        __tablename__ = 'city'
        id = Column(Integer, primary_key=True)
        city = Column(String(80))
        state = Column(String(80))
        country = Column(String(80))

        hashtags = relationship("Hashtag", secondary=hashtag_location_table, backref="city")
        tweets = relationship("Tweet", backref="city")
Location has a many-to-many relationship with Hashtag. It also has a one-to-many relationship with Tweet (one Location to many Tweets).

'city', 'state', 'country' are the same as the real one.  
# RESTful API

To document our RESTful API we used Apiary. Apiary allows you to create documentation for APIs very easily.
 
[View Apiary documentation](http://docs.tweetcity.apiary.io)

###Tweets
You can get all tweets or just an individual one.

* View all Tweets
    `/api/tweets/ [GET]` This request will list all of the tweets.

* View an individual Tweet
    `/api/tweet/{tweet_id} [GET]` This request returns the information of an individual tweet found by it's unique tweet id.

###Hashtags
You can get all hashtags or just an individual one.

* View all Hashtags
    `/api/hashtags/ [GET]` This request will list all of the hashtags.

* View an individual Hashtag
    `/api/hashtag/{hashtag_id} [GET]` This request returns the information of an individual hashtag found by it's unique hashtag id.

###Locations
You can get all locations or just an individual one.

* View all Locations
    `/api/locations/ [GET]` This request will list all of the locations.

* View an individual Location
    `/api/location/{location_id} [GET]` This request returns the information of an individual location found by it's unique location id.



# Search Capability

At first we use Flask_Whooshalchemy, but it's not compatible with python3 and not compatible with our server. We tried to get it work in python3 and it works, but it never works on our server (sudo access related issue).

Currently, the search will do the following:  
1. Uses animedb.me/search/<search_query> to search in their database.  
2. Compare the return animes name, if the whole search query is in that name, then it is a match.  
3. Use all the matches to do a full text search in our database, return the and & or tweets results.