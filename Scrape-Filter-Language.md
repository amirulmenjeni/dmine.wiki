# About SFL

SFL is a scrape filtering language that determine which components
are to be collect, and which to be ignored. This means that it only 
need to concern itself with boolean operations, and not arithmetical 
ones, to filter the scraped data.

# Syntax

##  Tokens

### Dynamic Tokens

There are two types of tokens in SFL that a spider's developer is 
required to define; an **identifier** token and a **storable** token 
(also called as *argument variable*).

The identifier token is used to *identify* components and its attributes.
For example, in 

`post { score > 1 and 'nice' in title}`,

we see that we 
have `post` as a component, and `score` and `title` as its attributes.

On the other hand, the storable token is used to *store* values, which 
is then passed to the `ScrapeFilter` object defined in a spider 
(see [creating a spider wiki page](Creating-A-Spider) for details). For example, 
in `@scan_limit = 99`, we see that `@scan_limit` is a storable
token, and the value token `99` is stored in it. A storable token
only accepts [value tokens](#value-tokens) 
(i.e. boolean, string, and integer).

### Value Tokens



### Operator Tokens




## Basic Syntax



# EBNF Expression

We use EBNF (Extended Baccus-Naur Form) expression to describe SFL
for concise understanding of its grammar.