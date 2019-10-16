# Flexbox and Templating
## Dictionary
###  
*  **flex-start:** Aligns items on the left side of the flexbox container.
*  **flex-end:** Aligns items on the right side of the flexbox container.
*  **center:** Aligns items in the center of the flexbox container.
*  **space-between:** Items are spread horizontally evenly
*  **space-around:** Items are spread horizontally with equal spacing around them
*  **space-evenly:** items are distributed so that the spacing between any two items (and the space to the edges) is equal.
*  **baseline:** Aligns items to the textbox baseline of the flexbox container
*  **stretch:** Items extend along the flexbox container
*  **display:** defines a flex container; inline or block depending on the given value. It enables a flex context for all its direct children.
*  **flex-direction:** establishes the main-axis, thus defining the direction flex items are placed in the flex container.
*  **flex-basis:** defines the default size of an element before the remaining space is distributed. It can be a length (e.g. 20%, 5rem, etc.) or a keyword. 
*  **row (default):** left to right in ltr; right to left in rtl
*  **row-reverse:** right to left in ltr; left to right in rtl
*  **column:** same as row but top to bottom
*  **column-reverse:** same as row-reverse but bottom to top
*  **flex-grow:** defines the ability for a flex item to grow if necessary.
*  **flex-shrink:** defines the ability for a flex item to shrink if necessary.
*  **flex-wrap:** allow the items to wrap as needed with this property.
*  **nowrap :** all flex items will be on one line It is the default of flex-wrap
*  **wrap:** flex items will wrap onto multiple lines, from top to bottom.
*  **wrap-reverse:** flex items will wrap onto multiple lines from bottom to top.
# Handlebars 
## Dictionary
### 
*  **Handlebars.js** is a popular templating engine that is powerful that separate the generation of HTML from the rest of  JavaScript and write cleaner code.
*  **Block helpers:** are just like the regular ones, but they have an opening and a closing tag (like the #if and #each built-ins). These helpers can modify the HTML and content they are wrapped around.

# All About Handlebars:

Handlebars.js is a popular templating engine
To add to your code download the latest version from http://handlebarsjs.com/ (Harici bir siteye bağlantılar.) then add a script tag to the library in your HTML
Can also use a CDN (Content Delivery Network) version
Add templates by using a script tag with a special type attribute
Helpers are JavaScript functions that you can call from your templates
Call a helper by using it as an expression: ex. {{name of helper}}
Block helpers have an opening and closing tag
# All About Flexbox:

Parent element = Flex container
Child element = Flex item
Flex layout is based on flex flow directions
There is a main axis (right to left) and a cross axis (top to bottom)
display: flex; defines a flex container
flex-direction establishes the main axis
flex-wrap allows flex items to wrap instead of all trying to fit on the same line
flex-grow and flex-shrink allow items to change sizes
flex-basis defines the default size of an element
justify-content determines how items are aligned on the main axis (think float left or right)
align-items determines how items are aligned on the cross axis
align-content will change the alignment of a flex items content
align-self allows you to override the default alignment