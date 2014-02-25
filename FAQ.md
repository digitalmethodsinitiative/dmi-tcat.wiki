### Why DMI-TCAT?
We attempt to lower the barrier of entry to Twitter research by providing a freely available platform built on publicly available data  which requires little or no custom programming and scales to datasets of hundreds of millions of tweets using consumer hardware. DMI-TCAT provides robust and reproducible data capture and analysis, allow easy import and export of data, interlink with existing analytics software, and guarantee methodological transparency by publishing the source code.

### What kind of data can I capture?
Our tool connects to Twitter using the [tmhOAuth](https://github.com/themattharris/tmhOAuth) library to retrieve tweets via both the streaming API and the REST API.
* you can capture a [one percent random sample](https://dev.twitter.com/docs/api/1.1/get/statuses/sample) of all tweets passing through Twitter. 
* you can [track](https://dev.twitter.com/docs/api/1.1/post/statuses/filter) tweets containing specific keywords in real-time. 
* You can [follow tweets](https://dev.twitter.com/docs/streaming-apis/parameters#follow) from a specified set of up to 5000 users
* you can [search for tweets](https://dev.twitter.com/docs/api/1.1/get/search/tweets) up to about a week old. (Keep in mind that the REST API explicitly [omits](https://dev.twitter.com/docs/using-search) an unknown percentage of tweets).
* you can get the last 3200 tweets for each user in a set
* You can reconstruct a dataset from a list of ids and can export such a list as well. Along the same line, we provide import scripts for [yourTwapperKeeper](https://github.com/540co/yourTwapperKeeper) databases or a set of Twitter JSON files captured by other means (e.g. [streamR](http://cran.r-project.org/web/packages/streamR/)). 

### What is a query bin and how can I formulate queries?
A collection is defined in a so-called “query bin”, i.e. a list of tracking criteria consisting of single or multiple keyword queries, hashtags, and specific phrases. For example, a bin like [globalwarming, ’global warming’, #IPCC] would retrieve all tweets containing one of these three query elements and combine them into a single dataset, stored as a group of related tables in the database. 

See Twitter's documentation on [tracking criteria](https://dev.twitter.com/docs/streaming-apis/parameters#track) on how to formulate correct queries.

### Data selection?

DMI-TCAT enables the flexible constitution of a subsample. After selecting a dataset, as defined by a query bin, different techniques to filter the dataset are available. By sub-selecting from the dataset, you can zoom in on a specific time period or on tweets matching certain criteria. You can choose to:
* include only those tweets matching a particular phrase such as a word, hashtag or mention
* exclude tweets matching a specific phrase
* focus on tweets by particular users or tweets mentioning a specific (part of a) URL. 
All input fields accept multiple phrases or keywords to specify (AND) or expand (OR) the selection via Boolean queries. After updating the overview, a summary of the selection is generated.

### What kind of analyses can i do?
* Tweet statistics and activity metrics include overall activity metrics, frequency lists of hashtags, mentions, URLs, hosts, etcetera. All these statistics can be calculated per hour, day, week, month, year or for a custom interval.
* Tweet exports allow you to retrieve random samples of your selection, lists of retweets, etcetera.
* Networks exports include mention and reply networks, co-hashtag graph, various bi-partite graphs
* Experimental modules include the cascade, sentiment analysis, and associational profiler

#### How do I analyze DMI-TCAT's network outputs?

We made a Gephi Tutorial for working with DMI-TCAT's mention networks: http://www.youtube.com/watch?v=snPR8CwPld0

### What is the general architecture of DMI-TCAT?
DMI-TCAT is written in PHP and organized around a MySQL database positioned between the capture and analysis parts of the system. Data are retrieved by different modules controlled in regular intervals by a supervisor script (using the cron scheduler present in all Unix-like operating systems), which checks whether the capturing processes are running and, if necessary, restarts them. A separate script translates shortened URLs. Database contents are analyzed in a two-stage process: the selection of a subsample precedes the application of various analytical techniques. 

![DMI-TCAT architecture](https://tools.digitalmethods.net/coword/dmi-tcat_files/dmi-tcat-architecture.png)

### What hardware do I need?
We are currently running DMI-TCAT on a cheap Linux machine with four processor cores, a 512GB SSD, and 32GB of RAM, using the default LAMP stack. At the time of writing, we have captured over 700 million tweets and basic analyses for even the largest query bins – over fifty million tweets in a single dataset – generally complete in under a minute, allowing for iterative approaches to analysis. More complex forms of analysis, such as the creation of mention networks, can take several minutes to complete, however. 

### Where can I learn more about DMI-TCAT?

We have written an [academic paper](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/FAQ#wiki-how-do-i-cite-dmi-tcat) about DMI-TCAT. It explains the rationale behind DMI-TCAT and introduces the various components of our toolset.

### How do I cite DMI-TCAT?

When you use DMI-TCAT in an academic research project, please reference our paper about DMI-TCAT: Borra, Erik & Rieder, Bernhard (2014). _Programmed Method. Developing a Toolset for Capturing and Analyzing Tweets_. Aslib Journal of Information Management 66(3).

### Who uses DMI-TCAT?

DMI-TCAT was originally developed for humanities and social science scholars studying Twitter data at the university of Amsterdam (the Netherlands). It has also been used for empirical research projects at Aalborg Universitet (Copenhagen, Denmark), Goldsmiths University (London, UK), Yale University (New Haven, USA), and the ARC Centre of Excellence for Creative Industries and Innovation (Queensland University of Technology, Australia). We'd love to hear about others using DMI-TCAT!