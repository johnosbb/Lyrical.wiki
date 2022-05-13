# Regular Expressions in VSCode

There are 12 characters with special meanings: the backslash \, the caret ^, the dollar sign $, the period or dot ., the vertical bar or pipe symbol |, the question mark ?, the asterisk or star *, the plus sign +, the opening parenthesis (, the closing parenthesis ), the opening square bracket [, and the opening curly brace {, These special characters are often called “metacharacters”. Most of them are errors when used alone.

```sh

Put Everything in quotes

Find: .+
Replace: "S0"

Remove quotes

Find: "(.+)"
Replace: "S1"

Replace everything in quotes "(.+)" This creates a grouping (), then $1 refers to the first group


```

```sh

Swap the order of two words

Find: (\w)(\w)
Replace: "S2 $1"
 (\w) creates a group consisting of a single word



```

```sh

to Match any single character (except a line break), we use a .
Text: yearn
Find: y.
Replace: "S2 $1"
 (\w) creates a group consisting of a single word



```
	.