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

A `ScrapeFilter` is an object composed of components used to filter scraped 
data and argument variables to pass user-input into the spider. 

What components exists in a target website is in the liberty of
the spider's developer to define. For example, if our target 
website `mydomain` is a generic forum website where there exists registered
users, sub-forums, and several instances of forum threads in 
each sub-forums, you may want to distinguish each of these
items as different components, and each of these unique components
should have different attributes that make its instance as unique
as possible (e.g. usernames for the user component, titles for
the thread components, etc).

With these three components in our hand, we can then define them in our
spider's scrape filter by overwriting the *abstract method* called
`setup_filter(self, sf)`. The `sf` parameter is the `ScrapeFilter` object
we want to define for our spider.

```python
def setup_filter(self, sf):
    # Defining the components.
    sf.add_com('user', info='A registered user in the forum.')
    sf.add_com('sub_forum', info='A sub-forum.')
    sf.add_com('thread', info='An instance of a thread in a sub-forum.')

    # Defining each component's attribute.
    user = sf.get('user')
    user.add('username', info='The username of the registered user.')
    user.add('age', info='The age of the user.')
    
    sub_forum = sf.get('sub_forum')
    sub_forum.add('title', info='The title of the sub-forum.')
    sub_forum.add('thread_count', info='The number of threads created in the sub-forum.')

    thread = sf.get('thread')
    thread.add('title', info='The title of the thread.')
    thread.add('author', info='The username of the author who started the thread.')

    # Continued below...
```

So far we have added our components. But what if we want to allow the user to pass 
argument to our spider? For instance, if we want to let our user to specify which 
sub-forum(s) to crawl, we can add an *argument variable* to our scrape filter `sf` to
let the user specify the title of the sub-forums to scrape from.

```python
    # ...Continuation
 
    sf.add_var('sub_forums', default='all',\
               info='A comma separated list of sub-forum titles to scrape from.')
```

We set the default value of the argument variable called `sub_forums` to 'all'.
By default, the value passed to an argument variable will be stored as type `str`.
To change the value type, assign your desired type e.g. `int` to the optional `type` 
parameter of the `add_var` method.

You can also create your own custom type. In our case, we want to store the
value passed to our `sub_forums` argument variable as a list. So, we'll just need
a method to convert the comma separated list string into an actual string.

```python
def __type_to_list(value):
    return [value.strip() for value in value.split(',')]
```

And then we can pass the method `__type_to_list` to the `type` parameter.

```python
   # ...Continuation

    # If the passed value is 'animals, technologies, puzzles', then
    # by the type __type_to_list, the passed value will be stored as 
    # ['animals', 'technologies', 'puzzles'], i.e a list object.
    sf.add_var('sub_forums', default='all', type=MyDomainSpider.__type_to_list,\ 
               info='A comma separated list of sub-forum titles to scrape from.')
```

We have finished defining our Scrape Filter. In the next section, we'll see how we 
can use our `ScrapeFilter` object to help our spider filter data easily.

### Scraping And Filtering Data

pass

We have finished creating our spider.
                