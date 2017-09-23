# About Dmine's Scrap Filter

Dmine employ a scrap filtering technique based on the idea that every site are made up of different components with different set of attributes. Its purpose is to reduce the amount of data collected by the spiders to minimize storage usage. 

Taking the popular site [Reddit](https://www.reddit.com) for example, the core components that we can observe from [Reddit](https://www.reddit.com) are the user posts/submissions and user comments. Each of these components hold attributes. Using the same example, some of the attributes that we can see from a reddit post (user submission) is its title, its score and its author. And some of the attributes that we can see from a user submitted comment is its comment text and its score.

Obviously, each sites are constructed with various different components that make each site unique. Therefore, dmine's scrap filtering technique allow developers to define their own components (and its attributes with it) for their own unique spiders. Read this page about [creating a spider](Creating-A-Spider) to learn more.

At the end of the day, dmine's scrap filter can help both developers and users in filtering out the data to be collected to a database during/after a spider process us running. For example, a reddit spider developer can check if a post/submission object named `post` should be scraped or not depending on its title by simply calling the if clause `if post.should_scrap('title', scraped_title_data):`. The user can then simply use the filter `post{/title:"funny" in title}` to only collect posts with a title containing the world "funny".

**Note**: The scrap filter's purpose is decide whether or not a component of the target site should be scrapped or not. To pass data from user-input to the spider, see [Spider Input](http://github.com/amirulmenjeni/dmine/wiki/Spider-Input).

# Quick Start: Usage

### Using Scrap Filter

To scrap a site using a spider named`my_spider` with the scrap filter `my_scrap_filter`:

    dmine -s my_spider -f my_scrap_filter

For example, to scrape all reddit posts in the front page hot section with at least 5000 upvotes (scores),
and have the string "oblivion" or "fallout" contained in the title from the subreddit r/gaming:

     dmine -s reddit -f "p{/s:x >= 500/t:'oblivion' in x or 'fallout' in x/r:x == 'gaming'}"

If you think feel that the scrap filter string is a bit unreadable, don't worry! A longer, but less compact alternative of the above command would be:

    dmine -s reddit -f\
    "post{/score: score >= 500 /title: 'oblivion' in title or 'fallout' in title /subreddit: subreddit == 'gaming'}"

The two commands shown above would yield the same result. One difference you can observe between the two commands is that the first variation uses symbols to represent the scrap component (`p` representing `post`) and its options (`s`, `t`, and `r` representing `score`, `title`, and `subreddit` respectively). The second variation use the names of the scrap components and options instead. Another difference is that the placeholder for each scrap option value for the first variation is `x`, but the second variation use its respective scrap option name to improve readability.

As you may have expected, the general syntax for a scrap filter would be:

    component_1{/option_1: value_1 /option_2: value_2 ...} component_2{/option_1: value_1 ...} ...

where `component_N` and `option_N` is the name or symbol (defined by the spider's developer) of the components and options respectively.

### Getting The Detail Of A Given Spider's Scrap Filter

To find out the names or symbols of each components supported by a spider called `my_spider`, simply run the command

    $ dmine -F my_spider

For example, to see the scrap components of a spider named `reddit`, run:

```
$ dmine -F reddit

post (p):
A user submitted content to a subreddit (i.e. submission). Not to be confused with a comment.
    title (t): 
        Value type : STRING_COMPARISON
        Info       : The title of the post.
    score (s): 
        Value type : INT_RANGE
        Info       : The score of the post (i.e. upvotes/downvotes).
    subreddit (r): 
        Value type : STRING_COMPARISON
        Info       : (No info available)
    allow-subreddit (A): 
        Value type : LIST
        Info       : Specify which subreddit(s) allowed to be scraped.
    block-subreddit (B): 
        Value type : LIST
        Info       : Specify which subreddit(s) not allowed to be scraped.

comment (c):
A user submitted comment to a particular post.
    text (t): 
        Value type : STRING_COMPARISON
        Info       : 
    score (s): 
        Value type : INT_RANGE
        Info       : 
```
### Value Types Of Scrap Options

Assigning value types to each scrap option allows for easy validation of the input given by the user. It also helps in telling the user to know how to filter a certain scrap component using the scrap component's options. The following table summarizes the currently available value types for scrap options.


| Type | Used For | Examples | Explanation|
|---|---|---|---|
| STRING_COMPARISON | Filtering a component based on its string attribute | `post{/title: 'awesome' in title and not ('gore' in title)}`| Scrape any post with the string `'awesome'` it the title, and no string `'gore'` must exist in the title.|
| INT_RANGE | Filterng a component based on its numerical attribute | `post{/score: score > 0}` | Scrape any post with positive score. |
| TIME_COMPARISON | Filtering a component based its date and time attribute | `post{/time-posted: 1y 3M 2d 8h 9m 8s}` | Scrape any post that are within the posted time of 1 year, 3 months, 8 hour, 9 minutes and 8 seconds. |

 