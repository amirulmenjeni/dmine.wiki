# A Spider's Purpose

A spider does three things in general:
- Define its Scrape Filter, so that users can use [SFL](Scrape-Filter-Language)
  with the spider to filter data collection. This includes creating components
  and optionally, argument variables to pass to the spider.
- Scrape the target website using any method its creator prefers. During scraping,
  the scraped data should be fed into the scrape filter in order to allow
  users filter the scraped data.
- Pass the scraped items into the output stream.

# Setting Up A Spider

### Basic Class Structure Of A Spider Class

Suppose you want to create a spider for a scraping http://www.mydomain.com. 
Each spider class has a unique name attribute. It is a good practice to name 
the spider's name corresponding to its target site's domain. 
Hence in this case, we'll name our spider `mydomain`.

The basic structure of a spider class would look like this:

```python
    from dmine import Spider, ComponentLoader  

    class MyDomainSpider(Spider):
        name = 'mydomain'

        def setup_filter(self, component_group):
            # TODO: Define scrap filter.
            pass

        def start(self):
            # Do scraping here...

            # Send 'my_component' data into the output stream.
            yield ComponentLoader('my_component', { 
                    'field_1': 'value_1', 
                    'field_2': 'value_2'
            })
```

Every spider that runs under **dmine** should inherit the Spider class from `dmine`
module.

### Defining The Spider's Scrape Filter

A Scrape Filter is an object composed of components used to filter scraped 
data and argument variables to pass user-input into the spider. 

What components exists in a target website is in the liberty of
the spider's developer to define. For example, if your target 
website is a generic forum website where there are users,
sub-forums and a forum thread, you may want to call each of these
items a different components, and each of these unique components
should have different attributes that defines the component.



We have finished creating our spider.
                