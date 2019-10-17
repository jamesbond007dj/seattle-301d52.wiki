grid-column-start: - specifies a grid item's start position on the horizontal axis grid-column-end: - will extend a grid item across multiple columns *Both of the above default to left to right for positive values, to change the direction to right to left simply input a negative value.

grid-column-end: span - can be used to specify the desired column width (instead of using start and end positions) grid-column-start: span - can be used to specify the desired column width relative to it's end column *span only works with positive numbers!

grid-column: - sets the column start and column end values at once

grid-row-start: - specified a grid item's start position on the vertical axis grid-row-end: - will extend a grid item across multiple rows *Both of the above default to top to bottom for positive values, to change the direction to bottom to top simply input a negative value.

grid-row: - sets the row start and row end values at once

grid-area: - sets the grid row start / grid column start / grid row end / grid column end

order: - changes the order of grid items (all grid items are automatically set to 0)

grid-template-column: - sets the width of the columns grid-template-row: - sets the width of the rows

grid-template-(column or row): repeat (#, width) - will set the number of columns/rows and their width grid-template-column: (num)fr - 'fr' divides the columns or rows into fractions

grid-template - allows you to set grid template column and grid-template row properties at once

Grid
Grid is another versatile layout creation tool. It is similar to flexbox (one-dimensional system), but primarily focus on column and row manipulations in a grid-like layout (two-dimensional system).
The main advantage of using grid is the ability to manipulate vertical alignments. While flexbox has similar capability, but grid has finer controls.
It is the most powerful layout tool for responsive design because you can completely rearrange where each grid goes without having to write a crap ton of messy CSS rules.
 (Links to an external site.)Regular Expressions
In javascript, it is often used in conjunction with search() and replace() for text manipulation.
Some of the practical use of regex involves parsing / formatting JSON data or largely unorganized text into usable asset.
It is also very useful in validating / scraping / wrangling data.
It comes with a ton of syntax for finding search pattern.

#  Regular Expressions QUIZ
### 
* Which expressions are extremely useful in extracting information from any text by searching for one or more matches of a specific search pattern? **REGULAR**
* What is called  ^ and $ ? **Anchors **
* What is called  * + ? and {} ? **Quantifiers**
* What is called  | or [] ? **OR operator **
* What is called  \d \w \s ? and **Character classes**
* data validation (for example check if a time string i well-formed)
* How can you find all pages that contain a certain set of words  in a specific order? **by data scraping or web scraping**
* How can you transform data from “raw” to another format? **by data wrangling**
* How can you catch all URL GET parameters, capture text inside a set of parenthesis? **by string parsing**

## NOTATION
### 
* ^The       matches any string that starts with The
* end$       matches a string that ends with end
* ^The end$   exact string match (starts and ends with The end)
* roar       matches any string that has the text roar in it
* abc*       matches a string that has ab followed by zero or more c 
* abc+       matches a string that has ab followed by one or more c
* abc?       matches a string that has ab followed by zero or one c
* abc{2}     matches a string that has ab followed by 2 c
* abc{2,}    matches a string that has ab followed by 2 or more c
* abc{2,5}   matches a string that has ab followed by 2 up to 5 c
* a(bc)*     matches a string that has a followed by zero or more copies of the sequence bc
* a(bc){2,5}  matches a string that has a followed by 2 up to 5 copies of the sequence bc
* a(b|c)     matches a string that has a followed by b or c 
* a[bc]      matches a string that has a followed by b or c 
* \d       matches a single character that is a digit 
* \w         matches a word character (alphanumeric character plus underscore) -> Try it!
* \s         matches a whitespace character (includes tabs and line breaks)
* .          matches any character 