# Scrap Filter

Dmine employ a scrap filtering technique based on components that make up the whole target site. Taking the popular site [Reddit](https://www.reddit.com) for example, the core components that we can observe from [Reddit](https://www.reddit.com) are the user posts/submissions and user comments. Each of these components hold attributes. Using the same example, some of the attributes that we can see from a reddit post is its title, its score and its author. And some of the attributes that we can see from a user's submitted comment is its comment text and its score.

Obviously, each sites are constructed with various different components that make each site unique. Therefore, dmine's scrap filtering technique allow developers to define their own components (and its attributes with it) for their users. 

At the end of the day, dmine's scrap filter can help both developers and users in filtering out the data to be collected to a database during webcrawling process. For example, a reddit webcrawler developer can check if a post/submission object named `post` should be scraped or not depending on its title by simply calling the if clause `if post.should_scrap('title', scraped_title_data):`. The user can then simply use the filter `post{/title:"funny" in title}` to only collect posts with a title containing the world "funny".

## Quick Start: Usage

To scrap a target site called `target` with the scrap filter `my_scrap_filter`:

    dmine target -f my_scrap_filter

For example, to scrape all reddit posts in the front page hot section with at least 5000 upvotes (scores),
and have the string "oblivion" or "fallout" contained in the title from the subreddit r/gaming:

     dmine reddit -f "p{/s:x >= 500/t:'oblivion' in x or 'fallout' in x/r:x == 'gaming'}"

If you think feel that the scrap filter string is a bit unreadable, don't worry! A longer and less compact alternative of the above command would be:

    dmine reddit -f\
    "post{/score: score >= 500 /title: 'oblivion' in title or 'fallout' in title /subreddit: subreddit == 'gaming'}"



## Quick Start: Defining Components (For Developers)