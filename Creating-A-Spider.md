# A Spider's Purpose

A spider does three things in general:
- Define its [Scrap Filter](Scrap-Filter) and its [Spider Input](Spider-Input).
- Take in user's input ([Scrap Filter](Scrap-Filter) for filtering and [Spider Input](Spider-Input) for passing data),
  and use the input to determine spider's behaviour.
- Pass the scraped items to the output (by using the `yield` operator) in the `start(self)` method.

# Setting Up A Spider

### Basic Class Structure Of A Spider Class

Suppose you want to create a spider for a scraping http://www.mydomain.com. Each spider has a unique name attribute. It is a good practice to name the spider's name corresponding to its target site's domain. Hence in this case, we'll name our spider `mydomain`.

The basic structure of a spider class would look like this:

```python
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

            yield { 'field_1': 'value_1', 'field_2': 'value_2', ... }
            pass
```

### Setting Up Scrap Filter In The Spider Class

Let's say our target site `mydomain` made up of several key components integral to the site's contents: A user submission, and a user profile. Suppose that each user submission have a title and a score rating. And a user profile have generic attributes such as username and number of submissions submitted a particular user has submitted. Obviously, both of these key components (submission, and user profile) can have much more attributes than what was stated. For clarity, we will keep the components and its attributes simple.

Thus, from the site's description above, we have observed its components (and the attributes with it):

    - User Submission  <--- We call this a 'scrap component'.
        - Title <--- and we call this a 'scrap option'.
        - Score

    - User Profile
        - Username
        - Submission Count

Now, we have some components to set up our scrap filter. We just need to specify which type of filtering technique does each scrap option use. In other words, what is the value expected by each of the scrap options given? The answer to this depends on what kind of data you want your scrap option of a scrap component to filter; do you want to get a comment post with specific range of score, or do you want to get a submission with a specific title?

You can read more about the different types of scrap filter option value [here](Scrap-Filter#value-types-of-scrap-options). Shown below is an example of the type of scrap option value for each scrap option:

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

Let's begin setting up our code for defining our component group (and therefore, our scrap components). We define our spider's scrap filter inside the `setup_filter(self, spider_input)` method, which is an abstract method
inherited from `DmineSpider` class:

```python
    # Don't forget to import ScrapComponent class and ValueType class.
    from scrap_filter import ScrapComponent, ValueType   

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
             info='Title of the submission.'
         )
         submission.add_option(
             'score', ValueType.INT_RANGE, symbol='s', 
             info='Range of score of the submission.
         )
 
         # Define the scrap options for the component named 'user'.
         user.add_option(
             'username', ValueType.STRING_COMPARISON, symbol='t', 
             info='The user's username string.'
         )
         user.add_option(
             'submission-count', ValueType.INT_RANGE, symbol='s', 
             info='The user's submission count.'
         )
```

That's it -- we have defined our scrap filter for our spider class. Bravo!

### Setting Up Spider Input In The Spider Class

The process of setting up spider input isn't far too different from how we [previously set up a scrap filter](Creating-A-Spider#setting-up-scrap-filter-in-the-spider-class). We only need to define our input names and its expected values. You can optionally set their default value, and similar to scrap filter setup, you can optionally assign a (unique) symbol and the info for each spider input.

Suppose we want to allow the user to specify directly the URL of the page to scan. We can use spider input to allow the user to pass a specific URL where a collection of submissions is put. We also allow the user to configure the limit of submisions collected.

We define our spider input inside the `setup_input(self, spider_input)` method, which is another abstract method of `DmineSpider`.

```python
# Don't forget to import Input class.
from spider_input import Input, InputType

def setup_input(spider_input):
    url = Input('url', InputType.STRING, default='/', symbol='u',
                info='The URL of the page to scan for submissions.')
    limit = Input('limit', InputType.INTEGER, default=10, symbol='l',
                  info='The limit on the number of submissions to be collected.')
```

And that's how we setup our spider input. In the next section we'll see how we can use the scrap filter and the spider input to help our spider do its job.        

### Start Scraping.

Once we have set up our spider's [scrap filter](Creating-A-Spider#setting-up-scrap-filter-in-the-spider-class) and [filter input](Creating-A-Spider#setting-up-spider-input-in-the-spider-class), we can finally start controlling the behaviour of our spider inside the `start(self)` method.

```python
    def start(self):
        # Get the url to scan submissions.
        scan_url = self.spider_input.get('url').val()
        
        # Get the limit on how many submissions to collect.
        limit = self.spider_input.get('limit').val()

        # 
        # ...
        # Collect the submissions using whichever method you prefer,
        # by e.g. by using an API, from scratch or using scrapy.
        # ...
        # 
   
        # Get the submission and user scrap components.
        sub = self.component_group.get('submission')     
        usr = self.component_group.get('user') 

        submissions_collected = 0
        for submission in submissions:
            # Determine if we should scrape this submission before 
            # sending it to output.
            if sub.get('title').should_scrap(submission.title) and\
               sub.get('score').should_scrap(submission.score):
                yield {
                    'title': submission.title,
                    'score': submission.score
                }
                submissions_collected += 1
            
            # Stop collecting submissions when the limit is reached.
            if submissions_collected == limit:
                break
```

We have finished creating our spider.
                