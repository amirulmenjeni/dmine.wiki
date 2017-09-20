# Scrap Filter

Dmine employ a scrap filtering technique based on components that make up the whole target site. Taking the popular site [Reddit](https://www.reddit.com) for example, the core components that we can observe from [Reddit](https://www.reddit.com) are the user posts/submissions and user comments. Each of these components hold attributes. Using the same example, some of the attributes that we can see from a reddit post is its title, its score and its author. And some of the attributes that we can see from a user's submitted comment is its comment text and its score.

Obviously, each sites are constructed with various different components that make each site unique. Therefore, dmine's scrap filtering technique allow developers to define their own components (and its attributes with it) for their users. 

At the end of the day, dmine's scrap filter can help both developers and users in filtering out the data to be collected to a database during webcrawling process. For example, a reddit webcrawler developer can check if a post/submission object named `post` should be scraped or not depending on its title by simply calling the if clause `if post.should_scrape('title', scraped_title_data):`. The user can then simply use the filter `post{/title:"funny" in title}` to only collect posts with a title containing the world "funny".

## Quick Start: Usage

To scrap a target site called `target` with the scrap filter `my_scrap_filter`:

    `dmine target -f my_scrap_filter`

## Quick Start: Defining Components (For Developers)