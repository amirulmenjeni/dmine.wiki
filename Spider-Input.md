# About Spider Input

A spider input is basically an argument to be passed from to the spider. It is up to the spider developer to specify what input (and what kind of data it is) to be passed to the spider, as well as what is it used for. 

In contrast to [Scrap Filter](Scrap-Filter), the purpose of the spider input is not to be used as a filtering mechanism, but simply to pass data to the spider. For example, a spider may allow the user to choose a specific URL to scan instead of using a filter to scan the whole site and look for that specific URL. Clearly, obtaining the needle directly from the user is much more faster than looking for a needle in a haystack.

# Quick Start: Usage

### Obtaining the available spider input for a specific spider.

To know the inputs expected by a specfic spider (e.g. `reddit`), run the following command:

    $ dmine -I reddit
    scan-subreddit (r):
        Input type    : STRING
        Default value : all
        Info          : A comma separated list of subreddits to be scanned.
    limit (l):
        Input type    : INTEGER
        Default value : None
        Info          : The limit on how many posts will be scanned.

We can see from the output above the input arguments (`scan-subreddit`, `limit`) and their respective symbol, input data type, default value, and info.

### Passing spider input for a specific spider.

Suppose that we want to run the `reddit` spider (whose spider input detail is shown in [this section](#obtaining-the-available-spider-input-for-a-specific-spider)). And suppose we only want to scan some specific subreddits instead of using the default subreddit _r/all_. We also want to limit the number of posts scanned to 500.
Thus, we can run the spider like so:

    $ dmine -s reddit -i "/scan-subreddit: gaming,nintendo /limit: 500"

According to the detail of the spider input for the `reddit` spider, argument passed to the optional argument `-i` above will make the `reddit` spider to only scan from _r/gaming_ and _r/nintendo_. The spider will also scan not more than 500 posts.

    