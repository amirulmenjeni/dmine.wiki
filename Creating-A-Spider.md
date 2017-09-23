# A Spider's Purpose

A spider does three things in general:
- Define its [Scrap Filter](Scrap-Filter) and its [Spider Input](Spider-Input).
- Take in user's input ([Scrap Filter](Scrap-Filter) for filtering and [Spider Input](Spider-Input) for passing data),
  and use the input to determine spider's behaviour.
- Store the scraped items to a database.

# Setting Up A Spider

### Basic Class Structure Of A Spider Class

Suppose you want to create a spider for a scraping http://www.mydomain.com. Each spider has a unique name attribute. It is a good practice to name the spider's name corresponding to its target site's domain. Hence in this case, we'll name our spider `mydomain`.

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

### Setting  Up Scrap Filter In The Spider Class

We define our spider's scrap filter inside the `setup_input(self, spider_input)` method, which is an abstract method
inherited from `DmineSpider` class.

For example, let's say our target site `mydomain` made up of several key components integral to the site's contents: A user submission, and a user profile. Suppose that each user submission have a title and a score rating. And a user profile have generic attributes such as username and number of submissions submitted a particular user has submitted. Obviously, both of these key components (submission, and user profile) can have much more attributes than what was stated. For clarity, we will keep the components and its attributes simple.

Thus, from the site's description above, we have observed its components (and the attributes with it):

    - User Submission  <--- We call this a 'scrap component'.
        - Title <--- and we call this a 'scrap option'.
        - Score

    - User Profile
        - Username
        - Submission Count

Now, we have some components to set up our scrap filter. We just need to specify which type of filtering technique does each scrap option use. In other words, what is the value expected by each of the scrap options given? The answer to this depends on what kind of data you want your scrap option of a scrap component to filter; do you want to get a comment post with specific range of score, or do you want to get a submission with a specific title?

You can read more about scrap filter's option filtering types [here](#). Shown below is an example of the type of scrap option value for each scrap option:

    - User Submission
        - Title (STRING_COMPARISON)
        - Score (INT_RANGE)

    - User Profile
        - Username (STRING_COMPARISON)
        - Submission Count (INT_RANGE)

Since we already know the scrap components, its scrap options and the value types, we can finally set up our scrap filter. The whole thing shown above combined is what we call _component group_. In other words, a component group is what holds the scrap components together. The diagram below summarize the structure of a component group:

             COMPONENT_GROUP
            /        \       \       
          /            \       \
    SCRAP_COMPONENT_1  ...  SCRAP_COMPONENT_2
        /            \                    \
      /                \                   \
    SCRAP_OPTION_1    SCRAP_OPTION_2        ...

Let's begin setting up our code for defining our component group (and therefore, our scrap components):

    def setup_filter(component_group):

        # Add scrap component named 'submission'.
        submission = ScrapComponent('submission', symbol='p', help='A user submission.')
        component_group.add(submission)

         # Add scrap component named 'user'.
        user = ScrapComponent('user', symbol='u',help='A user of mydomain.')
        component_group.add(user)

         # Define the scrap options for the component named 'submission'.
         submission.add_option(
             'title', ValueType.STRING_COMPARISON, symbol='t', 
             help='Title of the submission.'
         )
         submission.add_option(
             'score', ValueType.INT_RANGE, symbol='s', 
             help='Range of score of the submission.
         )
 
         # Define the scrap options for the component named 'user'.
         user.add_option(
             'text', ValueType.STRING_COMPARISON, symbol='t', 
             help='Text contained in the comment.'
         )
         user.add_option(
             'score', ValueType.INT_RANGE, symbol='s', 
             help='The score of the comment.'
         )

That's it -- we have defined our scrap filter for our spider class. Bravo!

### Setting Up Spider Input In The Spider Class

The process of setting up spider input isn't far too different from how we [previously set up a scrap filter](#Setting  Up Scrap Filter In The Spider Class).
### Start Scraping.