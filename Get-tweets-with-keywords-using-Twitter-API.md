
#Get tweets with keywords using Twitter API

In order to access Twitter data, we need to register our application at http://apps.twitter.com and create a new app.

When the new app was created, we can find the **Consumer Key**, **Consumer Secret**, **Access Token**, and **Access Token Secret** were given under the **Keys and Access Tokens** tab. All of them are needed to authenticate our application.

## REST APIs versus Streaming API

These two kinds of APIs can both get tweets with keywords for us. Through a REST API, we can search for tweets that already been published, and it especially useful when we want to access timeline of a specific user or our own. The Streaming API can help us to look into the future, and it is useful when we want tweets with particular keywords or keep track with live events (Marco Bonzanini, 2016).

### * REST APIs -- Search API

The use of Search API is simple, as it has a lot of parameters available for us to set our query, such as count of tweets, time, languages, or locations (see https://dev.twitter.com/rest/reference/get/search/tweets). But its constrains are annoying, for example, the search index of time have a 7-day limit, and also the count of tweets to return has a maximum of 100. Following is the code to get 100 tweets with keyword "chase sapphire reserve" created prior to Nov. 04 2016.


    # Set oauth
    oauth = OAuth(ACCESS_TOKEN, ACCESS_SECRET, CONSUMER_KEY, CONSUMER_SECRET)
    twitter = Twitter(auth=oauth)

    file = open ("twitter_REST_test.json","w")

    # Return dict data
    data = twitter.search.tweets(q='chase sapphire reserve', until='2016-11-04', count='100')

    # Transform dict data into json format and write into file "twitter_REST_test.json"  
    json.dump(data, file)



### * Streaming API

The use of Streaming API is a little bit complicated. Once the connection is established to a streaming endpoint, twitter can push tweets to us synchronously. As we need to wait a little bit longer for a tweet with keyword "chase sapphire reserve", so the code was set to get tweets with keyword "chase", "sapphire", or "reserve". Part of the code was shown below. 


    #Custom StreamListener for streaming Twitter data.
    class CustomListener(StreamListener):

    #Generate file named "stream_%s.json".
        def __init__(self, fname):
            safe_fname = format_filename(fname)
            self.outfile = "stream_%s.jsonl" % safe_fname

    #Write data into the file.      
        def on_data(self, data):
            try:
                with open(self.outfile, 'a') as f:
                    f.write(data)
                    return True
            except BaseException as e:
                sys.stderr.write("Error on_data: {}\n".format(e))
                time.sleep(5)
            return True

        def on_error(self, status):
            if status == 420:
                sys.stderr.write("Rate limit exceeded\n".format(status))
                return False
            else:
                sys.stderr.write("Error {}\n".format(status))
                return True

    auth = OAuthHandler(CONSUMER_KEY, CONSUMER_SECRET)
    auth.set_access_token(ACCESS_TOKEN, ACCESS_SECRET)

    if __name__ == '__main__':
        query = sys.argv[1:] # list of keywords input from terminal
        query_fname = ' '.join(query) # string
        twitter_stream = Stream(auth, CustomListener(query_fname))
        twitter_stream.filter(track=query, async=True)

The full code and running result was pushed on https://github.com/yinkexin/Python-Exercise.

### Reference:
Bonzanini, M. (2016). Mastering social media mining with Python.