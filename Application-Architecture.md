## General Description of Application Architecture

![Application Architecture](http://tweetcity.me/static/img/architecture.png)

### Twitter API
The Twitter API has a resource to pull tweets by location (via their Search API). We are using a predefined set of locations that we want to find information about. Since we only care about tweets that actually have a location, we aren't bothering to pull entire tweet streams. This tweet data includes hashtag data as well which we are able to use to create our hashtag objects. We are only interacting with Twitter's API via our ETL script, which consumes the API and transforms the response into our data models. For more information about querying tweets by location, see [Twitter's Documentation for the Search API](https://dev.twitter.com/rest/public/search-by-place).

### ETL
ETL refers to Extract, Transform and Load. We are implementing this as a script we are using to pull information from the Twitter API and transform it into the schema we've chosen for our database, using our SQLAlchemy models. Then we insert the values into the database via the models so we can access them through the API. Specifically, we are pulling location data, tweet data, and hashtag data and storing it in our database. The ETL only accesses the database through our SQLAlchemy models which handle the actual SQL queries for us automatically. This means our ETL creates instances of the models, populates the data, and saves, or retrieves existing instances of the models and adds additional associations. The ETL script only interacts with the Twitter API and our SQLAlchemy models. In the future, we'd like to set up this script to run periodically so that our website stays current with the latest tweets and hashtags. For detailed information about the implementation of the ETL see [Data Scraping](Data-Scraping).

### Database
Our database consists of three objects: tweets, hashtags, and locations. We've define our fields on these objects depending on their data types. For example, the tweet creation date is a datetime value, and tweets have a character limit that we've specified as part of our schema. The relationships between our objects: a many-to-many relationship between tweets and hashtags, a many-to-many relationship between locations and hashtags, and a one-to-many relationship between locations and tweets. The many-to-many relationships have separate relation tables. The SQLAlchemy models are the only part of the application that directly interact with the database. The models handle table creation, insertions, deletions, and updates automatically as part of the ORM. For detailed information about the database design see [DB Models](Backend-Design#db-models).

### Models
We've defined the objects in our database design as SQLAlchemy models using it's ORM. This abstracts the database interaction for us so we aren't using straight SQL which is prone to user error. SQLAlchemy also handles table creation including automatically creating many-to-many association tables for our tweets to hashtags and hashtags to locations. The models are the only code that directly interact with the database. The ETL interacts with the models to retrieve, update, and inserting rows in the database, and the flask application only retrieves data via the models at this time. In the future, we may add REST actions for also inserting and updating. For detailed information about the SQLAlchemy model designs see [SQLAlchemy Models](Backend-Design#sqlalchemy-models).

### Flask Application
Our Flask application is essentially separated into two parts: The RESTful API, and the single page application that is the AngularJS frontend. The routes for the application include routes for each of our api calls (prefixed by /api/) and one catch-all route for routing all remaining requests into the single page application. This works because the complexity of the catch-all route is higher than the api routes, so Flask automatically uses the less complex routes first - note that the order of the routes does not matter. The Flask application also serves our static content by specifying our static directory via the 'static_url_path' when instantiating the app. The allows us to serve static files like our images and css without having their routes fall into the catch-all route. The static content is only used by the the AngularJS frontend. For detailed information about the implementation of the individual parts of the Flask Application see below.

### RESTful API
For detailed information about the implementation of the RESTful API see [RESTful API](Backend-Design#restful-api).

### AngularJS Frontend
For detailed information about the implementation of the AngularJS Frontend see [Frontend Design](Frontend-Design).

### Templates
For detailed information about the Templates see [Templates](Frontend-Design#templates).