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

## click_on_text

Clicks on the element that contains the given text.

### Attributes
1. a piece of text

### Usage
* `click_on_text 'Log in'`


## click_closest_to

Clicks on the element that is closest to the other given element.

### Attributes
1. selector
2. selector

### Usage
* `click_closest_to '.username' '.button'`


## execute

Executes a shell script. It works by calling sh -c , so don't expect bash magic to work here.

### Attributes
1. a shell command

### Usage
* `execute 'ls -l'`
* `execute 'http http://localhost:8080/api/reset'`


## read

Reads the text content or value to a variable.

### Attributes
1. selector
2. name of a variable

### Usage
* `read '.username' 'USERNAME'`

then you can use this as a variable in the keyword file:

* `log $$USERNAME$$`
