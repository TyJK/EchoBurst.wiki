There has been steady progress over the past week and a half, though perhaps not as much as we would have hoped. After running several iterations of Doc2Vec, a decent model has been produced, though it is substantial in size (1.6gb). We will likely have a much smaller model as we hope to base our final product on the scraped blog posts: the Reddit comments are simply a useful stand in. 

### What we've gotten done in the past week:

* #### Designed and implemented a working Doc2Vec model
* #### Created a test suite to allow for new comments to be added and compared with existing subreddits
* #### Further research into classification and Doc2Vec
* #### Accepted by Mozilla Pulse

Our Doc2Vec model is set up with a training suite that allows us to compare distantly labelled comments and return a list of related subreddits. While not a true classifier by any stretch, we feel that without a labelled dataset this is the best we can do and so this issue is at this time pending data collection. We will make an attempt to cluster the 'documents' (subreddits) to form more cohesive, unsupervised categories to see if we can gain better results, but most likely supervised learning will be the solution.

As such, our top priority now is quality data collection. We've learned how to create unsupervised feature models and reliable labeled data is needed to transform those features into a proper classification model. 

### Obtaining a labelled dataset for topic classification through one of the following means

- #### Step 1: Generate lists of vetted blog sites that have a consistent topic and clear opinion on said issue. 
- #### Step 2: Commit to a web scraping method, most likely Portia as it's only limit is number of active spiders at a time. Failing that we will write our own. 
- #### Step 3: Run crawlers over the list of vetted blogs and collect each sentiment/topic combination into a separate file
- #### Step 4: Move forward with constructing the classifier
- #### Step 5: Filter existing comments as best as we can for each topic/sentiment and then manually classify each one. Hopefully we can have 250 of each sentiment on which to test and tune the classifier

While we work on creating our custom corpus, we will also be actively seeking new contributors. 

### Finding contributors
* #### This is one area we've been neglecting, but we are hopeful in the coming weeks to attract more contributors as the repo becomes more populated, and hopefully more demonstrative. 
* #### We also have a workshop near the end of the month that we hope will allow us to bring several new people on board. 
* #### The presentation we wanted to have finished by now isn't done, so that will be a priority to have finished before any opportunities catch us unprepared. 

We're hoping to have the corpus constructed in the next week, and from there it becomes a matter of finding the parameters that generate the best results. Contrary to our intention, the topic detection and the sentiment analysis will be done almost simultaneously and if we can get acceptable results we'll be moving on to actually creating the extension. Here’s hoping.