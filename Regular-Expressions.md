# Regular Expressions in VSCode

There are 12 characters with special meanings:
- the backslash \
- the caret ^
- the dollar sign $
- the period or dot . - match any character except a line break
- the vertical bar or pipe symbol |
- the question mark ?
- the asterisk or star * - indicates repeat
- the plus sign +
- the opening parenthesis (
- the closing parenthesis )
- the opening square bracket [
- the opening curly brace {

These special characters are often called “metacharacters”. Most of them are errors when used alone.

## Put Everything in quotes
```sh
Find: .+
Replace: "$0"
```


## Remove quotes
```sh
Find: "(.+)"
Replace: $1

Replace everything in quotes "(.+)" This creates a grouping (), then $1 refers to the first group


```

## Swap the order of two words
```sh



Find: (\w)(\w)
Replace: "S2 $1"
 (\w) creates a group consisting of a single word



```

```sh

to Match any single character (except a line break), we use a .
Text: yearn
Find: y.
Replace: "$2 $1"
 (\w) creates a group consisting of a single word

```

## Extract word from HTML source

```html
<h4 id="2-1-abundance">1. Abundance</h4>
<h4 id="3-2-ad-infinitum">2. Ad Infinitum</h4>
<h4 id="4-3-admirable">3. Admirable</h4>
<h4 id="5-4-adoration">4. Adoration</h4>
<h4 id="6-5-affable">5. Affable</h4>

```

```sh
Find: (<h4.+>\d{1,100}). (.+[^<])(</h4>)
Replace: $2

This gives

Abundance
Ad Infinitum
Admirable
Adoration
Affable

(<h4.+>\d{1,100}) matches the <h4 id="2-1-abundance">1. section
(.+[^<]) matches the word, for example, Abundance
(</h4>) matches the remaining part </h4>

These create three groups $1 $2 and $3

````

## Remove Paragraph Tags

```sh

Find: (<p>)(.+)(</p>)
Replace: $2

```
## Remove a colon at the end of a line

```sh
Find: (.:)$
Replace: 
```

## Add a colon to the end of a line

```sh
Find: $
Replace: :
```


# Generic Regular Expressions

## Find words beginning with a sequence of letters

```sh
Find: ^wordpattern
```
If you wish to match lines beginning with the word stop followed by a space:
```sh
Find: ^stop\s
```
Or, if you wish to match lines beginning with the word stop, but followed by either a space or any other non-word character you can use
```sh
Find: ^stop\W
```

## Example of Replacing Parts of a Sentence

Given:

```html
font-family:'Z003','Verdana'; font-weight:456; font-style:italic;
```

Remove the second font entry

```regex
Find: (font-family:)('.+'),('.+')
Replace: $1$3
```

```html
font-family:'Verdana'; font-weight:456; font-style:italic;
```

	.