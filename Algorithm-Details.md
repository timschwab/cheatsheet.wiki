# Add a snippet

# Drop a snippet

# View dropped snippets

# Restore a snippet

# Destroy a snippet

# Edit a snippet

# Search a snippet

# Tokenizing process

- lowercase everything (including keywords)
- turn unneeded characters into whitespace
	- replace(/[^\s\da-z]|(\s)/g, " ") - from list of allowed characters
- get rid of unneeded words
	- replace(/\b(the)\b|\b(and)\b|\b(is)\b|\b(to)\b|\b(by)\b|\b(is)\b|\b(in)\b|\b(with)\b/g, "") - built from list of ignored words
- get rid of unneeded whitespace
	- replace(/\s+/g, " ")
- end up with just tokens separated by spaces
	- split(" ")
- add to redis
- recalcuate scores
- (potentially in the future, only keep the top 100 to make the search faster)

# Indexing process

# Scoring process

# Searching

The goal is for no search to ever take more than 100ms (except for stress tests).

When a query is received, it is tokenized using the above process. The resulting tokens should have a precalculated sorted set of snippets and scores. So, we just combine all of those entries. If the search query had two tokens, the command would look like this: `ZUNIONSTORE ~~results 2 [first token]-scores [second token]-scores`.
* Time complexity: `O(S) + O(R log(R))` with `S` being the sum of the sizes of the input token score sorted sets, and `R` being the number of elements in the resulting ~~results sorted set.

Get the resulting snippet indices with this command: `ZREVRANGEBYSCORE ~~results +inf 1 WITHSCORES LIMIT 25`.
* Time complexity: `O(log(R))` with `R` being the number of elements in the ~~results sorted set.

Finally, go through each snippet and get the stringified JSON data with a simple `GET [snippet index]`.
* Time complexity: `O(1)`, because the `LIMIT` on the number of snippets to `GET` is 25.

## Total time complexity

So, the total complexity of the algorithm is `O(S) + O(R log(R)) + O(log(R)) + O(1)` = `O(S) + O(R+1 log(R))` = `O(S) + O(R log(R))`, which is exactly the same complexity as the first step. So, that first step of the search algorithm is the bottleneck.

Is this a restrictive bottleneck? It definitely could be, yes. If the user searches for two terms that are used 1000s of times but never together, then R = S, so the complexity is `O(S log(S))`. This is not a horrible result but on enterprise scale systems where some terms can be used 1000000s of times, this would be unworkable. Remember that CheatSheet indexes the solution for terms, so if a very common word like "of" is not removed from the indexing process and it gets searched for, it could definitely be an issue.

## Possible methods of getting speed-up

Some sort of caching could mitigate this, potentially. For every search query, created a new redis key that contains the results and that expires in 48 hours, or upon a user refresh. When a search comes in, first check the cache. If it is there, use it. Otherwise, do the normal search.

If a scored term has > 10000 results, then we rescore without the solution index. Then if it has > 10000 results again with only the keywords and problem, then we rescore with only the keywords. If it still has > 10000 results, then we keep it and figure out other ways of getting speed-up.

After scoring the results, get the top 1000 results and store them in a new redis set: `[token]-scores-ranked`, and search on this limited set instead of the entire `[token]-scores`. This would give an upper bound on S, therefore also an upper bound on R: 1000 * number of search tokens. I would guess this would be enough be redis to be quite performant.

## Future features

One day we really should account for common spelling mistakes. Each term would go to a mapping table, and if it is a misspelled word, translate it and keep track of the translation, alerting the user.