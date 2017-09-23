# A Spider's Purpose

A spider does three things in general:
- Define its [Scrap Filter](Scrap-Filter) and its [Spider Input](Spider-Input).
- Take in user's input ([Scrap Filter](Scrap-Filter) for filtering and [Spider Input](Spider-Input) for passing data),
  and use the input to determine spider's behaviour.
- Store the scraped items to a database.

# Setting Up A Spider

### Basic class structure of a spider class.

Suppose you want to create a spider for a scraping www.mydomain.com. Each spider has a unique name attribute. It is a good practice to name the spider's name corresponding to its target site's domain. Hence in this case, we'll name our spider `mydomain`.

The basic structure of a spider class would look like this:

    from dmine_spider import DmineSpider    

    class MyDomainSpider(DmineSpider):
        name = 'mydomain'

        # Define this spider's scrap filter in this method.
        def setup_filter(self, component_group):
            # TODO: Define scrap filter.
            pass

        # Define this spider's input in this method.
        def setup_input(self, spider_input):
            # TODO: Define spider input.
            pass
     
        # This is where your spider start doing its job,
        # taking into account its scrap filter and its spider input.
        def start(self):
            # TODO: Start scraping.
            pass

### Setting up scrap filter in the spider class.

We define our spider's scrap filter inside the `setup_input(self, spider_input)` method, which is an abstract method
inherited from `DmineSpider` class.

For example, let's say our target site `mydomain` made up of several key components integral to the site's contents: A user submission, a user profile, and a comment post to give a comment to a user submission. Suppose that each user submission have a title and a score rating. And a user profile have generic attributes such as username and number of submissions submitted. The site also keep track of each comment's score. Obviously, each of these key components (submission, user profile, and comments) can have much more attributes that what was stated above. For clarity, we will keep the components and its attributes simple.

Thus, from the site's description above, we have observed its components (and the attributes with it):

- User Submission
  - Title
  - Score

- User Profile
  - Username
  - Submission Count

- Comments
  - Text
  - Score

Now, we have some components to set up our scrap filter. We just need to specify what kind of type of value does each component's options filter? Below are the type of value that each option in each component are expected to filter (written in a paranthesis). You can read more about scrap filter's option value types [here](#).

- User Submission
  - Title (STRING_COMPARISON)
  - Score (INT_RANGE)

- User Profile
  - Username (STRING_COMPARISON)
  - Submission Count (INT_RANGE)

- Comments
  - Text (STRING_COMPARISON)
  - Score (INT_RANGE)



### Setting up spider input in the spider class.

### Start scraping.