# Overview

This is the main class for the crawler. After one has constructed a ``Crawler``, they may begin crawling from an input Summoner by using its ``run`` method, which, if the input Summoner is crawlable, will open its ``crawl`` method on a new thread, which runs indefinitely, crawling and backtracking in a loop until either its ``stop`` method is called asynchronously which will safely cause the crawl to come to a stop, or there are no more summoners to backtrack to, in which case it has a reached a *dead end*.

Below is a flowchart showing the logistics behind the crawler's operation, beginning from when ``run`` is called with an input Summoner (their Summoner name and Platform are inputted):

![](https://i.imgur.com/BvKHI9B.png)