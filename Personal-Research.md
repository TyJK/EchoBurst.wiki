Word2Vec Research

https://github.com/mantlecurve/word2vec/blob/master/README.MD

It was recently shown that the word vectors capture many linguistic regularities, for example vector operations vector('Paris') - vector('France') + vector('Italy') results in a vector that is very close to vector('Rome'), and vector('king') - vector('man') + vector('woman') is close to vector('queen') [3, 1].  

In certain applications, it is useful to have vector representation of larger pieces of text. For example, it is desirable to have only one vector for representing 'san francisco'. This can be achieved by pre-processing the training data set to form the phrases using the word2phrase tool, as is shown in the example script ./demo-phrases.sh. The example output with the closest tokens to 'san_francisco' looks like:

Several factors influence the quality of the word vectors: * amount and quality of the training data * size of the vectors * training algorithm
The quality of the vectors is crucial for any application. However, exploration of different hyper-parameter settings for complex tasks might be too time demanding. Thus, we designed simple test sets that can be used to quickly evaluate the word vector quality.
For the word relation test set described in [1], see ./demo-word-accuracy.sh, for the phrase relation test set described in [2], see ./demo-phrase-accuracy.sh. Note that the accuracy depends heavily on the amount of the training data; our best results for both test sets are above 70% accuracy with coverage close to 100%.
Word clustering
The word vectors can be also used for deriving word classes from huge data sets. This is achieved by performing K-means clustering on top of the word vectors. The script that demonstrates this is ./demo-classes.sh. The output is a vocabulary file with words and their corresponding class IDs, such as:
carnivores 234 carnivorous 234 cetaceans 234 cormorant 234 coyotes 234 crocodile 234 crocodiles 234 crustaceans 234 cultivated 234 danios 234 . . . acceptance 412 argue 412 argues 412 arguing 412 argument 412 arguments 412 belief 412 believe 412 challenge 412 claim 412
The quality of the word vectors increases significantly with amount of the training data. For research purposes, you can consider using data sets that are available on-line:
•	First billion characters from wikipedia (use the pre-processing perl script from the bottom of Matt Mahoney's page)
•	Latest Wikipedia dump Use the same script as above to obtain clean text. Should be more than 3 billion words.
•	WMT11 site: text data for several languages (duplicate sentences should be removed before training the models)
•	Dataset from "One Billion Word Language Modeling Benchmark" Almost 1B words, already pre-processed text.
•	UMBC webbase corpus Around 3 billion words, more info here. Needs further processing (mainly tokenization).
•	Text data from more languages can be obtained at statmt.org and in the Polyglot project.

Efficient Estimation of Word Representations in Vector Space Article (paywall)

Many current NLP systems and techniques treat words as atomic units - there is no notion of similarity between words, as these are represented as indices in a vocabulary. This choice has several good reasons - simplicity, robustness and the observation that simple models trained on huge amounts of data outperform complex systems trained on less data

This is a feather in the cap for the blog idea, though it still assumes that blogs and internet comments are not significantly different in a qualitative manner. 


https://nadbordrozd.github.io/blog/2016/05/20/text-classification-with-word2vec/

The basic idea is that semantic vectors (such as the ones provided by Word2Vec) should preserve most of the relevant information about a text while having relatively low dimensionality which allows better machine learning treatment than straight one-hot encoding of words. Another advantage of topic models is that they are unsupervised so they can help when labaled data is scarce. Say you only have one thousand manually classified blog posts but a million unlabeled ones. A high quality topic model can be trained on the full set of one million. If you can use topic modeling-derived features in your classification, you will be benefitting from your entire collection of texts, not just the labeled ones.


https://www.quora.com/How-does-word2vec-work

SG turns out to learn finer-grained vectors when one trains over more data. The main reason is that the CBOW smooths over a lot of the distributional statistics by averaging over all context words while the skipgram does not. With little data, this "regularizing" effect of the CBOW turns out to be helpful, but since data is the ultimate regularizer the skipgram is able to extract more information when more data is available.

The word2vec tool has two models: Skip-gram and continuous bag of words (CBOW). Given a window size of n words around a word w, the skip-gram model predicts the neighboring words given the current word. In contrast, the CBOW model predicts the current word w, given the neighboring words in the window.

So during word2vec training , in each step, every word is either (1) “nudged” or pulled closer to words that it co-occurs with, within a specified window or (2) nudged/pushed away from all the other words that it does not appear with. 

So the training process is essentially a tug of war of vectors (as Xin Rong mentions) that are being pulled closer or pushed further apart. The end of the training (sufficient iterations) produces as output, the magic, of words that are not only co-occurring in corpus to come closer, but also instances of words coming closer to each other even if they don’t co-occur (an example illustrated below) in corpus. The other non-intuitive consequence of this training is similar orientation of vectors between analogous words enabling simple vector algebra to discover analogous words, popularly illustrated everywhere (king - man + woman yielding queen).

The “tug of war” on words has an impact on the magnitude on word vectors. The vector magnitude of words that occur the most or the least in the corpus have lower magnitudes than those in the middle. For instance, in a 20 million unique word corpus, a word like “the” that occurs ~780,000 times has a vector magnitude of 2.39. A word that occurs just once in the corpus has a magnitude of .606; a word that occurs 64,00 times has a magnitude of 4.7. Words in the middle of the occurrence frequency scale, 2000–70,000 occurrences, range in magnitude from 4 to 12. This may be just a consequence of the fact that a frequently occurring word like “the” gets pulled closer in all directions, leading to the overall reduction in its magnitude - since its context spans nearly the whole corpus, for every neighbor word that nudges it in a certain direction, there is likely to be another neighbor word vector that nudges it closer to itself, in the exact opposite direction cancelling the effect of the previous nudge. The vector magnitudes are a relevance measure for the “important words” in a corpus. High frequency and low frequency words have low magnitudes, while those in the middle have high magnitudes - like a “Goldilocks zone”.


https://www.linkedin.com/pulse/short-introduction-using-word2vec-text-classification-mike

When you take the vector for 'King' and add it to difference vector produced from the subtracting the 'Man' vector from the 'Woman' vector, the resulting vector turns out land negligibly close to the the word embedding for the term 'Queen.'

This works because the way that the neural network ended up learning about related frequencies of terms ended up getting encoded into the W2V matrix. Analogous relationships like the differences in relative occurrences of 'Man' and 'Woman' end up matching the relative occurrences of 'King' and 'Queen' in certain ways that the W2V captures.    
Doc2Vec is an application of Word2Vec that takes the tool and expands it to be used on entire document, such as an article. In the simplest form, “naive” Doc2Vec takes the Word2Vec vectors of every word in your text and aggregates them together by taking a normalized sum or arithmetic mean of the terms. As you add your word vectors together over and over again, most of the terms will only show as noise and cancel each other out—a random walk, so to speak. But while the walk is mostly random, it will actually have a bit of drift. By looking at that drift—the aggregate direction of the text’s vectors—you end up getting the total topic direction. For example: we might imagine averaging all the words in the book A Tale of Two Cities. If you convert the entire text to Word2Vec vectors, the direction of the resulting single aggregate vector will drift towards embedded concepts such as “class struggle,” representing the major theme of the book.


http://sebastianruder.com/word-embeddings-1/

Word embeddings are one of the few currently successful applications of unsupervised learning. Their main benefit arguably is that they don't require expensive annotation, but can be derived from large unannotated corpora that are readily available. Pre-trained embeddings can then be used in downstream tasks that use small amounts of labeled data.

Another difference is the training objective: word2vec and GloVe are geared towards producing word embeddings that encode general semantic relationships, which are beneficial to many downstream tasks; notably, word embeddings trained this way won't be helpful in tasks that do not rely on these kind of relationships. In contrast, regular neural networks typically produce task-specific embeddings that are only of limited use elsewhere.

Continuous bag-of-words (CBOW)
While a language model is only able to look at the past words for its predictions, as it is evaluated on its ability to predict each next word in the corpus, a model that just aims to generate accurate word embeddings does not suffer from this restriction. Mikolov et al. thus use both the n words before and after the target word wt to predict it as depicted in Figure 4. They call this continuous bag-of-words (CBOW), as it uses continuous representations whose order is of no importance.
 
Skip-gram
While CBOW can be seen as a precognitive language model, skip-gram turns the language model objective on its head: Instead of using the surrounding words to predict the centre word as with CBOW, skip-gram uses the centre word to predict the surrounding words as can be seen in Figure 5.
 

http://mccormickml.com/2016/04/19/word2vec-tutorial-the-skip-gram-model/

First of all, you know you can’t feed a word just as a text string to a neural network, so we need a way to represent the words to the network. To do this, we first build a vocabulary of words from our training documents–let’s say we have a vocabulary of 10,000 unique words. We’re going to represent an input word like “ants” as a one-hot vector. This vector will have 10,000 components (one for every word in our vocabulary) and we’ll place a “1” in the position corresponding to the word “ants”, and 0s in all of the other positions. The output of the network is a single vector (also with 10,000 components) containing, for every word in our vocabulary, the probability that a randomly selected nearby word is that vocabulary word.

For our example, we’re going to say that we’re learning word vectors with 300 features. So the hidden layer is going to be represented by a weight matrix with 10,000 rows (one for every word in our vocabulary) and 300 columns (one for every hidden neuron).

 

Now, you might be asking yourself–“That one-hot vector is almost all zeros… what’s the effect of that?” If you multiply a 1 x 10,000 one-hot vector by a 10,000 x 300 matrix, it will effectively just select the matrix row corresponding to the “1”. Here’s a small example to give you a visual.
 
This means that the hidden layer of this model is really just operating as a lookup table. The output of the hidden layer is just the “word vector” for the input word.

http://mccormickml.com/2017/01/11/word2vec-tutorial-part-2-negative-sampling/

The authors of Word2Vec addressed these issues of training time in their second paper. There are three innovations in this second paper: 
1.	Treating common word pairs or phrases as single “words” in their model. 
2.	Subsampling frequent words to decrease the number of training examples. 
3.	Modifying the optimization objective with a technique they called “Negative Sampling”, which causes each training sample to update only a small percentage of the model’s weights. 

It’s worth noting that subsampling frequent words and applying Negative Sampling not only reduced the compute burden of the training process, but also improved the quality of their resulting word vectors as well.

Subsampling frequent words
There are two “problems” with common words like “the”:
1.	When looking at word pairs, (“fox”, “the”) doesn’t tell us much about the meaning of “fox”. “the” appears in the context of pretty much every word.
2.	We will have many more samples of (“the”, …) than we need to learn a good vector for “the”.
Word2Vec implements a “subsampling” scheme to address this. For each word we encounter in our training text, there is a chance that we will effectively delete it from the text. The probability that we cut the word is related to the word’s frequency. 
If we have a window size of 10, and we remove a specific instance of “the” from our text:
1.	As we train on the remaining words, “the” will not appear in any of their context windows.
2.	We’ll have 10 fewer training samples where “the” is the input word.
Note how these two effects help address the two problems stated above.
Sampling rate 

The word2vec C code implements an equation for calculating a probability with which to keep a given word in the vocabulary. wi is the word, z(wi) is the fraction of the total words in the corpus that are that word. For example, if the word “peanut” occurs 1,000 times in a 1 billion word corpus, then z(‘peanut’) = 1E-6. There is also a parameter in the code named ‘sample’ which controls how much subsampling occurs, and the default value is 0.001. Smaller values of ‘sample’ mean words are less likely to be kept.

 
 

Negative Sampling

Training a neural network means taking a training example and adjusting all of the neuron weights slightly so that it predicts that training sample more accurately. In other words, each training sample will tweak all of the weights in the neural network. Negative sampling addresses this by having each training sample only modify a small percentage of the weights, rather than all of them.

When training the network on the word pair (“fox”, “quick”), recall that the “label” or “correct output” of the network is a one-hot vector. That is, for the output neuron corresponding to “quick” to output a 1, and for all of the other thousands of output neurons to output a 0. With negative sampling, we are instead going to randomly select just a small number of “negative” words (let’s say 5) to update the weights for. (In this context, a “negative” word is one for which we want the network to output a 0 for). We will also still update the weights for our “positive” word (which is the word “quick” in our current example). The paper says that selecting 5-20 words works well for smaller datasets, and you can get away with only 2-5 words for large datasets.

Recall that the output layer of our model has a weight matrix that’s 300 x 10,000. So we will just be updating the weights for our positive word (“quick”), plus the weights for 5 other words that we want to output 0. That’s a total of 6 output neurons, and 1,800 weight values total. That’s only 0.06% of the 3M weights in the output layer!

The “negative samples” (that is, the 5 output words that we’ll train to output 0) are chosen using a “unigram distribution”. Essentially, the probability for selecting a word as a negative sample is related to its frequency, with more frequent words being more likely to be selected as negative samples.


https://blog.acolyer.org/2016/04/21/the-amazing-power-of-word-vectors/

In word2vec, a distributed representation of a word is used. Take a vector with several hundred dimensions (say 1000). Each word is representated by a distribution of weights across those elements. So instead of a one-to-one mapping between an element in the vector and a word, the representation of a word is spread across all of the elements in the vector, and each element in the vector contributes to the definition of many words.
If I label the dimensions in a hypothetical word vector (there are no such pre-assigned labels in the algorithm of course), it might look a bit like this:
 
Such a vector comes to represent in some abstract way the ‘meaning’ of a word. And as we’ll see next, simply by examining a large corpus it’s possible to learn word vectors that are able to capture the relationships between words in a surprisingly expressive way. We can also use the vectors as inputs to a neural network. If we denote the vector for word i as xi, and focus on the singular/plural relation, we observe that xapple – xapples ≈ xcar – xcars, xfamily – xfamilies ≈ xcar – xcars, and so on.

 

 

 

CBOW: The math I don’t yet understand
The training objective is to maximize the conditional probability of observing the actual output word (the focus word) given the input context words, with regard to the weights. In our example, given the input (“an”, “efficient”, “method”, “for”, “high”, “quality”, “distributed”, “vector”) we want to maximize the probability of getting “learning” as the output.
Since our input vectors are one-hot, multiplying an input vector by the weight matrix W1 amounts to simply selecting a row from W1.
 
Given C input word vectors, the activation function for the hidden layer h amounts to simply summing the corresponding ‘hot’ rows in W1, and dividing by C to take their average.
This implies that the link (activation) function of the hidden layer units is simply linear (i.e., directly passing its weighted sum of inputs to the next layer).
From the hidden layer to the output layer, the second weight matrix W2can be used to compute a score for each word in the vocabulary, and softmax can be used to obtain the posterior distribution of words.

http://mccormickml.com/assets/word2vec/Alex_Minnaar_Word2Vec_Tutorial_Part_I_The_Skip-Gram_Model.pdf

Also available: the same guy explaining CBOWs. This seems like a really good mathematical explanation for beginners. 
http://mccormickml.com/assets/word2vec/Alex_Minnaar_Word2Vec_Tutorial_Part_II_The_Continuous_Bag-of-Words_Model.pdf

Before we define the skip-gram model, it would be instructive to understand the format of the training data that it accepts. The input of the skip-gram model is a single word and the output is the words in 's context defined by a word window of size . For example, consider the sentence "I drove my car to the store". A potential training instance could be the word "car" as an input and the words {"I","drove","my","to","the","store"} as outputs. All of these words are one-hot encoded meaning they are vectors of length (the size of the vocabulary) with a value of at the index corresponding to the word and zeros in all other indexes. As you can see, we are essentially creating training examples from plain text which means that we can have a virtually unlimited number of training examples at our disposal.

 

 
 
 

http://www.apsipa.org/proceedings_2014/Data/paper/1179.pdf

This article discusses using w2v for document classification. This might be directly useful depending on how large the documents must be. If we only need a few sentences to classify, we might be in business.

A typical document classification system is composed of four components: text pre-processing, document vector extraction, discriminative modeling and document classifier. 

This is something to keep in mind: basic text encoding and cleaning will need to happen on the fly. Luckily I think the classifier we have is fast enough, but it might not be small enough. 

Among these components, the document vector extraction component is particularly important. Since different documents may involve different numbers of words, it is not trivial to represent a variable-length document as a fixed-length vector while keeping the most class discriminant information.
A popular approach to document vector extraction is based on various topic models. This approach first represents a document as a raw vector (e.g., TF-IDF), and then learns a group of topics B = {β1, β2, ...βK} based on the raw vectors of a large corpus. A document is then represented by the image vector of its raw vector projected onto the topic group B. Typical methods based on topic models include Latent Semantic Indexing (LSI) [1] and its probabilistic version, probabilistic Latent Semantic Indexing (pLSI) [2]. A more comprehensive approach is based on the Latent Dirichlet Allocation (LDA) model [3], which places a Dirichlet distribution as a prior on the topic distribution over B, and a document is represented by the posterior distribution that the document belongs to topics in B. The LDA-based approach usually delivers highly competitive performance on a number of NLP tasks including document classification, partly due to its nature of embedding documents in the low-dimensional semantic (topic) space.
Although word vectors have exhibited great potential on document classification in our previous work [4], the previous methods were rather simple. Particularly, we used the simple average pooling to extract document vectors, which ignores the distribution of word vectors in a class or a document. In this paper we argue that the distribution of word vectors is a more appropriate representation than the pooled centroid for a document or a class. Two models are presented in this paper: a class specific Gaussian mixture model (CSGMM) which models word vectors of a document class, and a semantic space allocation (SSA) model which represents a document as a posterior probability over a global GMM components in the word vector space.
Both the LDA-based approach and W2V-based approach represent a document as a low-dimensional continuous vector, and both embed semantic meanings in the vector. However, there are a number of fundamental differences between them. First, the LDA model learns the semantic group (topics) from a collection of documents, and thus the topics are specific to the training corpus; the W2V model learns the semantic embedding for each word, and hence the semantic meaning is ‘general’ for all documents in the same language. Second, the LDA model extracts topics by inferring shared patterns of word co-occurrences, hence purely frequency-driven; the W2V model, in contrast, extracts word semantic meanings by looking at context similarities, thus beyond a bag-of-words model. Third, the LDA-based approach derives document vectors from global topics and so can be regarded as a top-down approach, whereas the W2V-based approach derives document vectors from word vectors hence a bottom-up approach.
This section provides two classification approaches based on word vector distributions. The first approach ignores the document boundary and models the word vectors of each class as a Gaussian mixture model (GMM); the classification is then cast to a task of maximum posterior inference. The second approach constructs a global GMM and derives a document vector as the posterior probabilities over the GMM components.

The two models are called Class specific Gaussian mixture model (CSGMM) and the second is called Semantic Space Allocation (SSA). We would probably want SSA because the document boundaries are extremely important when looking at comments from different authors. Probably. 

The experiments were conducted with a text database published by sohu research center. This database involves 9 classes of web documents, including Chinese articles in the area of automobile, IT, finance, health, sports, tour, education, recruitment, culture and military. The total number of documents amounts to 16110, from which we selected 14301 documents (1589 per class) for model training, and the rest 1809 documents for test. 
The word2vec tool provided by Google4 was used to train the skip-gram W2V model and produce word vectors. A tool provided by Blei was used to train the LDA model and conduct inference.
We experimented with a multitude of discriminative models, including naive Bayesian, k-NN and SVM. The naive Bayesian and k-NN model were trained using the weka toolkit , and the SVM model was trained using the scikit-learn tool.
The first experiment examines the average pooling approach. This approach has been studied in [4] where the naive Bayesian model was used as the classifier. We experiment this approach with different classifiers in this study, and the results in terms of classification precession rate are reported in Table I. The dimension of the word vectors and the number of the topics in LDA are all set to 50, and hence the dimensions of the document vectors derived using these two approaches are equal to 50. From the results in Table I, we observe the W2V-based approach outperforms the LDA-based approach significantly, no matter which classifier is used. When the three classifiers are compared, the k-NN method outperforms the other two. Nevertheless, k-NN is a non-parametric approach and hence does not apply to large training data, so we choose SVM as the classifier in the following experiments.
 
  
Fig. 2 and Fig. 3 report the results of the two proposed approaches: the CSGMM model and the SSA model. The xaxis represents the number of Gaussian components M in the CSGMMs or the global GMM, and the y-axis represents the classification precession rate. For comparison, the performance of the LDA and W2V baseline (average pooling) are also presented. In addition, we also experiment a hybrid approach which concatenates the document vectors derived from the SSA model and by the average pooling approach, whose results are also shown in Fig 3. We can observe that the CSGMM approach tends to be less effective than the W2V baseline, even inferior to the LDAbased approach. This may be attributed to the generative nature of the model, which leads to inferiority on classification tasks. However, this approach enjoys the advantage with dynamic classes: for any newly added class, its GMM can be trained separately and added into the class group without difficulty. This is not possible for other approaches as the SVM needs to be fully re-trained.
The SSA model works well and may outperform the W2V pooling approach with a sufficiently large M. This is highly promising and indicates that the distributions of word vectors might be a better representation for documents. On the other
hand, the gain that the SSA model obtained is marginal, and at the cost of more computation. The hybrid approach reduces the gap between the SSA and pooling baseline when M is small, but does not improve the best performance in a significant way. It seems that the W2V baseline is rather hard to compete unless more powerful modeling techniques are applied, such as the Bayesian SSA approach.

This paper is a following work on W2V-based document classification. We argue that the distributions of word vectors within a document or a class provide a good semantic representation for the document or the class. Two approaches are proposed: the CSGMM approach models word vectors of a class with a class specific GMM and conducts document classification on these models, and the SSA model derives document vectors as posterior probabilities over the components of a global GMM. The experimental results show that the CSGMM approach works generally not as well as the average pooling baseline; however it is superior in the situation of dynamic classes. The SSA model delivers better performance than the average pooling baseline. Although marginal, this gain suggests that modeling distributions of word vectors is a promising research direction for document classification and related applications.


LDA

https://pdfs.semanticscholar.org/9f61/cb5bad96351bdbe619e770b566c87a645099.pdf

In this paper, we propose an LDA-based opinion model named Twitter Opinion Topic Model (TOTM) for opinion mining and sentiment analysis. TOTM leverages hashtags, mentions, emoticons and strong sentiment words that are present in tweets in its discovery process. It improves opinion prediction by modeling the target-opinion interaction directly, thus discovering target specific opinion words, neglected in existing approaches. Moreover, we propose a new formulation of incorporating sentiment prior information into a topic model, by utilizing an existing public sentiment lexicon. This is novel in that it learns and updates with the data. 

Example of capabilities: TOTM discovers ‘grilled’ is positive for sausage but not other targets. Able to model that the word ‘limited’ can describe battery life but is unlikely to be used to describe charger

Given a collection of documents (tweets), our first problem is to extract target-opinion pairs from each document. A target-opinion pair ht, oi consists of two phrases: a target phrase t which is the object being described, and an opinion phrase o which is the description. Target phrases are usually nouns and opinion phrases are usually adjectives, examples include (picture quality, good), (iPhone app, expensive) etc. 

Our next problem is to group the target-opinion pairs into clusters and identify the associated sentiments. The produced clusters should depend on the tweet corpus, as they should represent different aspects of the corpus. For example, given a tweet corpus which consists of various electronic products, we would like different products to be grouped into different clusters. Each target-opinion pair is assigned 2 latent labels, the first being aspect a indicating which cluster the pair belongs, the second label being sentiment r. The sentiment of a target-opinion pair refers to the polarity of the opinion phrase, which can be negative, neutral or positive. Finally, we would like to display a summary (high level view) of the obtained quadruples (t, o, a, r)


http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.186.2542&rep=rep1&type=pdf

We believe that a viewpoint summarization system would benefit from the ability to extract unlabeled viewpoints without supervision. Even if such clustering has inaccuracies, it could still be a useful starting point for human editors to select representative excerpts.

Thus, given a set of opinionated documents about a topic, we aim at automatically extracting and summarizing the multiple contrastive viewpoints implicitly expressed in the opinionated text to facilitate digestion and comparison of different viewpoints. Specifically, we will generate two types of multi-view summaries: macro multi-view summary and micro multi-view summary. A macro multi-view summary would contain multiple sets of sentences, each representing a different viewpoint; these different sets of sentences can be compared to understand the difference of multiple viewpoints at the “macro level.” A micro multi-view summary would contain a set of pairs of contrastive sentences (each pair consists of two sentences representing two different viewpoints), making it easy to understand the difference between two viewpoints at the “micro level.”

In this paper we propose to solve this challenge by employing the Topic-Aspect Model (TAM) (Paul and Girju, 2010), which is an extension of the Latent Dirichlet Allocation (LDA) model (Blei et al., 2003) for jointly modeling topics and viewpoints in text.

Reference to the above: conda install ldap3 for LDA, and specifically for the code written by this author: https://github.com/blade091shenwei/TAM_ccLDA. 

When it comes to extracting viewpoints, recent research suggests that it may be beneficial to model both topics and perspectives, as sentiment may be expressed differently depending on the issue involved. Content topics in this data might include things like sound quality, usability, etc., while the viewpoints might be the positive and negative sentiments. A word like speakers, for instance depends on the sound topic but not a viewpoint, while good would be an example of a word that depends on a viewpoint but not any particular topic.

Note that without supervision, TAM’s clustering is based only on co-occurrences and the patterns it captures may or may not correspond with the viewpoints we wish to extract. Nonetheless, we show in this research that it can indeed find meaningful viewpoints with reasonable accuracy on certain data sets.

We have experimented with simple bag of words features as baseline approaches, both with and without removing stop words, and found that the accuracy of clustering by viewpoint is better when retaining all words. This supports the observation that common function words may have important psychological properties. Thus, we do not do any stop word removal for any of our other feature sets. We find that we get better results by stemming the words, so we apply Porter’s stemmer to all of our features described.

Instead of representing documents as a bag of words, we will experiment with using features returned by a dependency parser. For this, we used the Stanford parser1 , which returns dependency tuples of the form rel(a, b) where rel is some dependency relation and a and b are tokens of a sentence. We can use these specific tuples as features, referred here as the full-tuple representation. One problem with this representation is that we are using very specific information and it is harder for learning algorithms to find patterns due to the lack of redundancy. One solution is to generalize these features and rewrite a tuple rel(a, b) as two tuples: rel(a, ∗) and rel(∗, b). We will refer to this as ´ the split-tuple representation.

We also hypothesize that lexical polarity information may improve our model. If we are using the full-tuple representation, then a tuple becomes more general by replacing the specific word with a + or −. In the case that both words are polarity words, we use two tuples, replacing only one word at a time rather than replacing both words with their polarity signs. To determine the polarity of a word, we simply use the Subjectivity Clues lexicon (Wilson et al., 2005) and as polarity values, positive (+), negative (-), and neutral (*).


Doc2Vec Research 

https://rare-technologies.com/doc2vec-tutorial/

Doc2Vec learns representations for words and labels simultaneously. One caveat of the way this algorithm runs is that, since the learning rate decrease over the course of iterating over the data, labels which are only seen in a single LabeledSentence during training will only be trained with a fixed learning rate. This frequently produces less than optimal results. I have obtained better results by iterating over the data several times and either randomizing the order of input sentences or manually controlling the learning rate over the course of several iterations. For example, if one wanted to manually control the learning rate over the course of 10 epochs, one could use the following:

 


https://github.com/linanqiu/word2vec-sentiments/blob/master/word2vec-sentiment.ipynb

Doc2Vec only takes in LabeledLineSentence classes which basically yields LabeledSentence, a class from gensim.models.doc2vec representing a single sentence. Why the "Labeled" word? Well, here's how Doc2Vec differs from Word2Vec. Word2Vec simply converts a word into a vector. Doc2Vec not only does that, but also aggregates all the words in a sentence into a vector. To do that, it simply treats a sentence label as a special word, and does some voodoo on that special word. Hence, that special word is a label for a sentence. LabeledSentence stores those two things -- a list of words and a label. However it doesn’t allow for multiple files to be fed in at once, so we will write a custom class. 

 

LabeledLineSentence simply takes a dictionary with keys as the file names and values the special prefixes for sentences from that document. The prefixes need to be unique, so that there is no ambiguity for sentences from different documents. The prefixes will have a counter appended to them to label individual sentences in the documents. 

The model is better trained if in each training epoch, the sequence of sentences fed to the model is randomized. This is important: missing out on this steps gives you really shitty results. This is the reason for the sentences_perm method in our LabeledLineSentences class. Now let’s use these vectors to train a classifier. First, we must extract the training vectors. Remember that we have a total of 25000 training reviews, with equal numbers of positive and negative ones (12500 positive, 12500 negative). Hence, we create a numpy array (since the classifier we use only takes numpy arrays. There are two parallel arrays, one containing the vectors (train_arrays) and the other containing the labels (train_labels). We simply put the positive ones at the first half of the array, and the negative ones at the second half.

 

We do the same for testing data – data that we are going to feed to the classifier after we’ve trained it using the training data. This allows us to evaluate our results. The process is pretty much the same as extracting the results for the training data. And find that we have achieved near 87% accuracy for sentiment analysis. This is rather incredible, given that we are only using a linear SVM and a very shallow neural network