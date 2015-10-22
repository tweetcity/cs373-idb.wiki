## Authentication  
The Twitter API requires developer to login with credentials before requesting any data. It uses [OAuth](https://dev.twitter.com/oauth) to authenticate application. Developers need to register on [https://dev.twitter.com/](https://dev.twitter.com/) first and generate a token for their application. We use application-only authentication here because only our program will make API calls to scrap data.

OAuth is well supported in Python3. With requests and requests_oauthlib, we can generate the oauth object using the twitter API token and pass it to our request call.

## Requesting data  
The RESTful API call can be tested [here](https://dev.twitter.com/rest/tools/console), most of them require authentication, which you can do by login with your Twitter ID.

For our project, we use the Python requests library to request json data from Twitter API. We use the [Search API](https://dev.twitter.com/rest/public/search) to get raw tweet data. Twitter has a limit on number of requests each application can make in every 15 minutes, so we also use [Get rate limit status](https://dev.twitter.com/rest/reference/get/application/rate_limit_status) to Keep track of our requests. Due to this limitation, we can only collect a certain amount of data. If you want to go beyond the limit, please check out the Twitter [Streaming API](https://dev.twitter.com/streaming/overview).

## Parsing data  