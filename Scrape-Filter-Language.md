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
(i.e. boolean, string, and number).

### Value Tokens

SFL has value tokens that is used to be compared with some 
component's attributes and assigned to some storables. The value
tokens are of three types:

1. **boolean**
   
e.g. `True`, `False`.

2. **string**

e.g. `"Hello World"`, `'hi'`, or `'c'`.

3. **number**

e.g. the integer `99` or the decimal `99.9999`.

### Operator Tokens

The symbols of operators in SFL follows closely the operator symbols
used in python. Below is a list of available operators in SFL and its
description.

Operator | Description
---------|--------------
`a == b` | Returns `True` if `a` and `b` matches.
`a != b` | Returns `True` if `a` and `b` does not match.
`a < b`  | Returns `True` if `a` is less than `b`.
`a <= b` | Returns `True` if `a` is less than or equal to `b`.
`a > b`  | Returns `True` if `a` is greater than `b`.
`a >= b` | Returns `True` if `a` is greater than or equal to `b`.
`a in b` | Returns `True` if the string `b` contains the substring `a`. 
           <sup>1</sup>
`(...)`  | Used to group a series of boolean operations.
`not`    | Negate any the returned value of other operators.

## Basic Syntax



# EBNF Expression

We use EBNF (Extended Baccus-Naur Form) expression to describe SFL
for concise understanding of its grammar.