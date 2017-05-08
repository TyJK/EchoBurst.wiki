# Resources 

This resource page is meant to collect all interesting or potentially useful documents pertaining to the various fields that will be drawn from in the making of the EchoBurst browser extension. 

## Sentiment Analysis and Natural Language Processing
The primary driver of the EchoBurst extension, that we hope to use to classify comments based on political leaning and how constructive/toxic they are. 

* ### Personal Research
  * [Word2Vec, LDA and Doc2Vec Research](https://github.com/TyJK/EchoBurst/wiki/Resources/Personal_Research)

* #### Helpful Communities
  * [Change My View Subreddit](https://www.reddit.com/r/changemyview/): Users of this subreddit post in the hopes of having their established view changed. They, and other commenters, can then award 'Deltas' (the mathematical symbol for change) to the comments that were most persuasive. This could be utilized to create a dataset of what constitutes a persuasive comment, using the Delta measure as a label. 
  * [SemEval - International Workshop on Semantic Evaluation](http://alt.qcri.org/semeval2017/)

* #### APIs
  * [Google's Perspective API](https://www.perspectiveapi.com): This API is able to detect and flag toxic comments, with some success. 
    * [Dangerous Minds Article on Perspective](http://dangerousminds.net/comments/googles_new_toxic-language_algorithm_is_surprisingly_terrible_at_detecting_)
    * [Popular Mechanics Article on Perspective](http://www.popularmechanics.com/technology/a25379/perspective-ai-google-comment-filter/)

* #### Research Articles
  * [Research on Determining Political Learning Using Sentiment Analysis](http://nclab.kaist.ac.kr/papers/Conference/politics_of_comments.pdf)
  * [Research on Teaching Computers to Detect Sarcasm (Abstract Only)](https://www.sciencedirect.com/science/article/pii/S0306457314000661)
  * [Article on Predicting Political Leaning Using Text Analysis](http://odintext.com/blog/text-analysis-predicts-your-politics-without-asking/)
  * [Identifying Partisan Slant in News Articles](https://link.springer.com/chapter/10.1007/978-3-319-47880-7_16): 
  * [Article on Twitter Comments about Abortion after George Tiller's Shooting](https://www.danah.org/papers/2010/BSTS-TwitterPolarization.pdf)
  * [Article on "Stance" Dataset](http://www.lrec-conf.org/proceedings/lrec2016/pdf/232_Paper.pdf)


## Datasets and Data Collection
We will need to collect substantial data sets in order to properly train our model to recognize political leaning and toxicity/constructiveness. 

* #### Datasets
  * [All of Reddit](https://www.reddit.com/r/bigquery/comments/3cej2b/17_billion_reddit_comments_loaded_on_bigquery/): A dataset consisting of over 17 billion comments taken from reddit. __Unlabeled__
  * [Reddit (May 2015)](https://www.kaggle.com/reddit/reddit-comments-may-2015): A small subset of the previously mentioned dataset. __Unlabeled__
  * [Up-to-date Reddit Dataset](http://files.pushshift.io/)
  * [Kaggle](www.kaggle.com): for supervised datasets.
  * [Knoema - Data Visualized Structurally](https://knoema.com/)
  * [Stance Dataset by Saif M. Mohammad](http://saifmohammad.com/WebPages/StanceDataset.htm)

* #### Data Collection Tools
  * [Comment Scraper Tool](http://www.scrapebox.com/comment-scraper): If we wish to scrape and test target web pages, this tool may be useful and more quickly implemented than a custom scraper. 
  * [Tumblr xKit extension](http://www.xkit.info/seven/download/): Tumblr has an extension called xKit that allows users to  target certain words and any posts with those target words will not show up on their newsfeed. I wouldn't call it a Data Collection Tool, but I wasn't sure where else to put it. It's just interesting to look at. [Here is a page with it's features](http://www.xkit.info/seven/features/). I encourage you all to go to xKit's tip page and check out the Blacklist and Whitelist posts features.
  * [Scrapy Python Web Scraping Library](https://scrapy.org)
  * [Portia Web Scraping Tool](https://scrapinghub.com/portia/)
  * [Import.io Web Scraping Tool](https://www.import.io/signup/)

## Cognitive Biases
In order to create a system that opens minds, we must understand them, and why they close off into echo chambers in the first place. Biases, particularly confirmation bias are well researched subjects and we must leverage this research to guide our approach. 

## Gamification
We will need to create a system that creates enough reward an incentive to keep people engaged with comments they might find distasteful, and certainly disagreeable. Gamification is one possible way to do this, and encompasses a wide range of approaches.

## Marketing
 * [Product Hunt](https://www.producthunt.com)
