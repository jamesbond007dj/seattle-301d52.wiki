# SMACSS and Responsive Web Design QUIZ
### 
* What are  three main components of Responsive web design ? **flexible layouts, media queries, and flexible media** 
* What are Relative Viewport Lengths ? **vw** (Viewports width ) **vh** (Viewports height) **vmin** (Minimum of the viewport’s height and width ) **vmax** (Maximum of the viewport’s height and width)
* True or False? Using the flexible grid formula we can take all of the fixed units of length and turn them into relative units. **True**
* What do Media queries provide ? **They provide the ability to specify different styles for individual browser and device circumstances, the width of the viewport or device orientation for example. Being able to apply uniquely targeted styles opens up a world of opportunity and leverage to responsive web design.**
* Which are three different logical operators available for use within media queries? **and, not, only**
* Ture or False ? The aspect-ratio and device-aspect-ratio features specifies the width/height pixel ratio of the targeted rendering area or output device. **True**
* What is a lightweight polyfill that only looks for min/max-width media types, which is perfect should those be the only media query types used? **Respond.js**
* Which approach does include using styles targeted at smaller viewports as the default styles for a website, then use media queries to add styles as the viewport grows? **Mobile First Approach**
SMACSS and Responsive Web Design
Media query is most often used in responsive web design. It can be written like any CSS tag / properties or in separate css file dedicated to specific media size then added as an attribute in link tag of your html file.
logical operators like 'and' 'not' 'only' can be used in @media to specify ranges.
Some of the most often used properties in media query are min-width and max-width. Those are meant for various viewport size of different devices.
A popular technique often used in responsive web design is Mobile First. Reason being that mobile screen is really small (400-600px width) so your design must look good in it. Plan that first because bigger screen offers more space to play around with.
The main goal of responsive design is to make sure all your contents scale smoothly in various viewport sizes. That means using percentage when specifying width or height and be mindful of viewport scaling.
 (Links to an external site.)FLOATS
While float can move your containers either to left or right side of things, there is a much better way to creating layout using flexbox and grid.
There are multiple issues with using float to create your layout. One good example is that contents inside a float container may be larger than its boundary, forcing rest of the trailing contents to be pushed below.
 (Links to an external site.)GRID
Essentially creating multiple containers that uses percentage width. The parent div will be 100% width while the child div(s) will break down to multiple boxes that add up to no more than 100% width of the parent div.
Flexbox also does it very well. I personally use it a lot. It also offers the ability to shrink or expand child div when there are additional space. Very versatile in responsive design.
 (Links to an external site.)SMACSS
This is a guidebook on developing your own CSS styles and rules. There are a lot of good rules listed in the guide and many I found myself practicing as well.
CSS reset is a good way to strip out some of the default values (like margin, padding, etc) so you can start clean when creating your own layouts.
ALWAYS target class for styling. Only use ID for javascript selector.
Modularize your CSS files down so it's more legible (colors.css, fonts.css, index.css, etc.). Just make sure to do @import in your main styles.css that chain them all together.
Don't get into the habit of using !important. It is a bad practice unless absolutely necessary, especially in group project.
Minimize depth of your CSS selector. This keeps your classes flexible and reusable.
Preprocessor such as SASS can be versatile in CSS. It allows variables, loops, and functions in your CSS. It will ultimately be compiled into legible css file using GULP, GRUNT, or Webpack.
