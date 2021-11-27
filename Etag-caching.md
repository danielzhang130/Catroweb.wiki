# summary

Cache translation result on the client's browser using etag. The client validates the cached response using the etag as key with the server, without sending the cached content. The server only needs to do minimal work to determine the validity of the cached content.

## project
etag = md5(title + description + credit) + target language

## comment
etag = md5(comment) + target language

# tracking the efficiency of etag caching

## option 1: only add cache hit counter to db

problem: unable to calculate percentage due to usage_counter starting at a different time

problem: unable to determine unique db entry without source_language and providers as keys

## option 2: add cache hit/miss counters to db

This way, cache rate can be calculated easily

problem: unable to determine unique db entry without source_language and providers as keys

## option 3: new entry with "cache" translation provider

Can leave source_language blank

problem: last modified date of entry by the real translation provider won't be updated, so will be purged by cron job at some point. What if this table is extended to cache the translation result? That result will also be deleted if last modified date is not updated. So, last modified date needs to be updated when that result is used as cached response (increment a counter in that entry?)