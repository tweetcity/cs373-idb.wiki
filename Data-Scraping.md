## Authentication  
The Twitter API requires developer to login with credentials before requesting any data. It uses [OAuth](https://dev.twitter.com/oauth) to authenticate application. Developers need to register on [https://dev.twitter.com/](https://dev.twitter.com/) first and generate a token for their application. We use application-only authentication here because only our program will make API calls to scrap data.

OAuth is well supported in Python3. With requests and requests_oauthlib, we can generate the oauth object using the twitter API token and pass it to our request call. We didn't include the token in our public code because it is a clear security concern. We are working on how to hide the code so we don't need to delete the token every time we push it to the public repo.

## Requesting data  
The RESTful API call can be tested [here](https://dev.twitter.com/rest/tools/console), most of them require authentication, which you can do by login with your Twitter ID. Notice that the Twitter ID must be registered in the developer website first. You need to register an app under the website then you can request a token.

For our project, we use the Python requests library to request json data from Twitter API. We use the [Search API](https://dev.twitter.com/rest/public/search) to get raw tweet data. Twitter has a limit on number of requests each application can make in every 15 minutes, so we also use [Get rate limit status](https://dev.twitter.com/rest/reference/get/application/rate_limit_status) to Keep track of our requests. Due to this limitation, we can only collect a certain amount of data. If you want to go beyond the limit, please check out the Twitter [Streaming API](https://dev.twitter.com/streaming/overview).

## Parsing data  
For each tweet in the json file, it contains more than 100 different values and we only need less than 10 of them, so we decide to parse the data and do a little filtering. We first filter out all the tweets without a location and without any hashtag, then we get the information we need as shown in this graph.

![](http://yuml.me/19fd2fbf)

Currently we don't have our database set up yet, so we decide to put them all in a json file, using unique tweet id as the key.