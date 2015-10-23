Our frontend is built entirely with AngularJS. We do this by first funneling all requests to flask to a single page application. We do this in our app.py file with:
```Python
@app.route('/', defaults={'path': ''})
@app.route('/<path:path>')
def index(path):
    return app.send_static_file('index.html')
```
Make sure to set a static directory in your Flask initialization so that those files don't get interpreted in this route. We plan on using a different route for making an exception for api calls. We put index.html in our static directory and included our angular file and the angular and bootstrap libs. In our angular file, we are able to define routes using the ngRoute module - [Angular provides a tutorial at the bottom of this page.](https://docs.angularjs.org/api/ngRoute/service/$route). This lets us use angular routing instead of Flask routing. To set up static pages, we created a template for each resource using angular's templating syntax, and loaded them with their corresponding routes. To fill this with static data, we defined an object with tweets, hashtags, and locations which get passed to the templates. This will make switching to the api easy because we can just swap those out for the api responses.

We also added a couple of embedded features to our app, Google Maps and Tweets. To do this we needed to load the javascript apis. (See [Google Maps](https://developers.google.com/maps/documentation/javascript/tutorial) and [Twitter](https://dev.twitter.com/web/javascript/loading)) We wanted the maps displayed prominently on our pages because it's the focus of our app. We were able to use Google's api to add pins to the maps with resource data depending on which resource page you're on.