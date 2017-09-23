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

### Setting up spider input in the spider class.

### Start scraping.