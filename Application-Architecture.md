## General Description of Application Architecture

![Application Architecture](http://tweetcity.me/static/img/architecture.png)

### Twitter API

### ETL
ETL refers to Extract, Transform and Load. This is the script we are using to pull information from Twitter and transform it into the schema we've chosen for our database. Then we insert the values into the database so we can access them through the API. Specifically, we are pulling location data, tweet data, and hashtag data and storing it in our database. For detailed information about how the ETL works see [Data Scraping](Data-Scraping).

### Database
Our database consists of three objects: tweets, hashtags, and locations. We've define our fields on these objects depending on their data types. For example, the tweet creation date is a datetime value, and tweets have a character limit that we've specified as part of our schema. For detailed information about the database design see [Backend Design](Backend-Design#db-models).

### Models

### Flask Application

### Rest Api

### Angular Frontend

### Templates