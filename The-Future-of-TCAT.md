# Migration from Twitter API v1 to v2
Twitter is slowly [deprecating API v1](https://twittercommunity.com/t/deprecation-announcement-removing-compliance-messages-from-statuses-filter-and-retiring-statuses-sample-from-the-twitter-api-v1-1/170500). Starting October 31, 2022, the statuses/sample endpoint will be retired which means TCAT's onepercent tracking will no longer work. 

Twitter as of April 29, 2022 [stopped approving new client applications to the API v1 statuses/sample and the statuses/filter endpoints](https://trello.com/c/n5kBSwFb/114-deprecation-announcement-removing-compliance-messages-from-statuses-filter-and-retiring-statuses-sample-from-the-twitter-api-v11) which will make it difficult to obtain the API keys needed to use TCAT. The statuses/filter endpoint is used by TCAT for both the follow and track features.

At an undecided point in the future, Twitter will fully retire the statuses/filter endpoint. It is therefore necessary to migrate to Twitter API v2.

# What can you do currently?
The Digital Methods Initiative is actively developing the [4CAT: Capture and Analysis Toolkit](https://github.com/digitalmethodsinitiative/4cat#-4cat-capture-and-analysis-toolkit) which supports Twitter's API v2 for the [Essential, Elevated, and Academic Research access levels](https://developer.twitter.com/en/docs/twitter-api). At this time 4CAT allows use of the `/search/` endpoint and [https://developer.twitter.com/en/docs/twitter-api/tweets/search/integrate/build-a-query](full use of Twitter's query tools) which combined with the new Academic Research access level allowing search of full history of tweets is quite powerful. However, currently 4CAT does not offer continuous tracking of queries like TCAT. 4CAT also offers a variety of analysis methods [including many of TCAT's methods](https://github.com/digitalmethodsinitiative/4cat/wiki/TCAT-4CAT-Comparison).

## Exporting data from TCAT


## Importing data to 4CAT


# Plans for the future