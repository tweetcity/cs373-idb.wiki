# What is the problem?  
Analyzing Tweets and other social media data is a very trendy things right now. Companies which care about public relations want to know how their customers think. Researchers want to use natural language processing to analyze online content better. Some company even starts to hire social media analyst to help their PR and marketing team (no, social media analyst != reading Facebook all day). But it is difficult for users to utilize information on the internet because there are too many data. We hope to use this opportunity to gain experience and maybe help others in the future.

The internet has millions of tweets flow around every seconds, but we want to get some customized and useful data from this tweets ocean. It is not easy, one of the problem is that Twitter has an API that requires authentication, which creates extra barrier for us to achieve our goal. Also since there are new tweets coming out every moments, we are actually mining non-static data here, which require extra caution to parse data. Users may input loose-style content and it may break the database.


# What are the use cases?
1. Users don't need to go to twitter.com to find tweet, so it doesn't have to risk being tracked.

2. Analyze data from tweets. Hashtag is a good way to collect unified data, we can then analyze the data to find interesting result about weather/mood/live events in a particular cities/area.

3. Emoji. [The Hook'em emoji](http://www.burntorangenation.com/2015/10/21/9586618/apple-ios-9-1-update-includes-hook-em-emoji). Emoji and Hashtag are two important parts of a tweet. Using our website, you can find more about the usage of a certain emoji for any city. Perhaps also find out what was the most used emoji in a particular city. What makes this feature all the more attractive is that Twitter's own search bar does not allow users to search via emojis, but our website definitely can. 