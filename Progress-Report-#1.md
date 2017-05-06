It's been a busy few weeks, but an initial iteration is taking shape. Some of the big accomplishments are:
* #### Gaining a solid grasp of the theoretical and practical aspects of how we might accomplish this goal. We are going to be moving ahead with using word2vec to create features, with various classification models being considered for how to use those features
* #### Setting up a quick and efficient process for cleaning text files into a useable corpus for word2vec modeling
* #### Creating a word2vec model based on data from Reddit that by most measures thus far applied has been quite successful.
* #### Creating a written proposal to be shown to potential contributors at the different AI and data meet-ups we've been/will be attending

We hope to start regular uploads once our topic classifier is, in the loosest sense of the word, working. We will also be posting our text cleaner and web scraping method at that time. Ideally this will be within a week, but that may not be feasible. Expanding on what is in the Roadmap, our current focus is on:
* ### Obtaining a labelled dataset for topic classification through one of the following means
  * #### Using Reddit comments we already possess, using subreddits as labels.
  * #### Web scraping, which in turn will be done through:
    * A free prebuilt scraper such as 80Legs or Import.io
    * Writing our own scraper using the scrapy library in Python

* ### Finding contributors
  * #### We have been going to meetings and making contacts, however we have yet to find active contributors, and particularly at this stage we need more people who can code to get the overhead needed to create a product proper out of the way

* ### Training a classifier to identify topic of a given comment or post
  * #### We currently believe that SVM will be our best bet, though a number of options are being investigated, including some unsupervised approaches. 

