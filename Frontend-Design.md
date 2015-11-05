## AngularJS

Our frontend is built entirely with AngularJS. We do this by first funneling all requests to flask to a single page application. We do this in our app.py file with:
```Python
@app.route('/', defaults={'path': ''})
@app.route('/<path:path>')
def index(path):
    return app.send_static_file('index.html')
```
Make sure to set a static directory in your Flask initialization so that those files don't get interpreted in this route. We plan on using a different route for making an exception for api calls. We put index.html in our static directory and included our app layout and assets (AngularJS, Bootstrap, etc.)

In our angular file, we are able to define routes using the ngRoute module - [Angular provides a tutorial at the bottom of this page.](https://docs.angularjs.org/api/ngRoute/service/$route). This lets us use entirely Angular routing instead of Flask routing. To set up static pages, we created a template for each resource using angular's templating syntax, and loaded them with their corresponding routes. To fill this with static data, we defined an object with tweets, hashtags, and locations which get passed to the templates. This will make switching to the api easy because we can just swap those out for the api responses.

## Reorganizing AngularJS for Phase II

## Templates

## Bootstrap and Navigation

To give the app a consistent look, we included Bootstrap and used the built in classes on our html. We were able to use this to create a static header on the top with our main navigation. We also used the jumbotron style to create the large maps under the header. We have additional navigation as pins in the google maps themselves. For example, the locations page has pins for each location that you can click on to take you to that's location's page. Similarly you can do this on the hashtags and tweets pages. Each of our individual pages also includes links to their related resources with their other data at the top. The main page also displays some current resources (which will be dynamic later) and also links to their general resource page.

## Embedded Media

We also added a couple of embedded features to our app, Google Maps and Tweets. To do this we needed to load the javascript apis in our index.html. (See [Google Maps](https://developers.google.com/maps/documentation/javascript/tutorial) and [Twitter](https://dev.twitter.com/web/javascript/loading)) We wanted the maps displayed prominently on our pages because it's the focus of our app. We were able to use Google's api to add pins to the maps with resource data depending on which resource page you're on. To do this all we needed were the latitude, longitude coordinates for the tweets. We decided to use embedded Tweets because then we didn't have to worry about displaying the tweet correctly - Twitter handles it for you. It creates a more polished interface. We needed to insert these from our Angular controllers by looping through the tweets and using the tweet's id.

## Phase II Goals

We'd like to add more embedded media such as images for locations. We'd also like to give the app a more customized design instead of being entirely default Bootstrap. We'll be switching our angular controllers to pull from our flask API and use this to populate our pages instead. We also need to expand the maps to work for many locations.