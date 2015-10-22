## Authentication  
The Twitter API requires developer to login with credentials before requesting any data. It uses [OAuth](https://dev.twitter.com/oauth) to authenticate application. Developers need to register on [https://dev.twitter.com/](https://dev.twitter.com/) first and generate a token for their application. We use application-only authentication here because only our program will make API calls to scrap data.

OAuth is well supported in Python3. With requests and requests_oauthlib, we can generate the oauth object using the twitter API token and pass it to our request call.

## Requesting data  

## Parsing data  