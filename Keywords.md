# Keywords

## click

Clicks on the chosen element. If the selector finds multiple elements, it will only click on the first element.

### Attributes
1. css selector

### Usage
* `click '.class'`
* `click '.something > .longer'`

## has_text

Checks if there's text on the page or the provided selector.

### Attributes
1. a piece of text

or

1. selector
2. a piece of text

### Usage
* `has_text 'Andy'`
* `has_text 'Hello world!'`
* `has_text '.login_panel' 'Login'` 

## input

Inputs text into the first empty input field or the input field defined by the selector.

### Attributes
1. a piece of text to input

or

1. selector
2. a piece of text to input

### Usage
* `input 'admin'`
* `input '.password' 'password'`


| click_on_text | text | click 'Log in' |
| click_closest_to | selector, selector | click_closest_to '.username' '.button' |
| input | text | input 'andy' |
| input | selector, text | input '.username' 'andy' |
| read | selector, variable | read '.username' 'USERNAME' |
| execute | text | execute 'ls -l' |