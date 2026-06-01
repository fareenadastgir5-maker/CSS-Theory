Answer these Question:
# 1 What is CSS and HOW DO YOU ADD It to an HTML page?

CSS stand for **Cascading Style Sheets**.It is a stylesheet language used to control the appearance and layout of web pages.
The main purpose of CSS (Cascading Style Sheets)is to control the appearance and layout of web pages. CSS helps developer make websites attractive by adding colors, fonts, spacing, borders, and responsive layouts. It separates the design from the HTML content, making websites easier to maintain and update.
## There are **three way** to add CSS to an HTML documents:
## 1. Inline CSS

CSS is written directly inside an HTML element using the style attribute.

Example:

<h1 style="color: blue;">Welcome</h1>

 ## 2. Internal CSS

CSS is written inside the <style> tag in the <head> section of an HTML document.

Example:

<head>
  <style>
    h1 {
      color: green;
    }
  </style>
</head>

## 3. External CSS

CSS is written in a separate .css file and linked to the HTML document using the <link> tag.

HTML File:

<head>
  <link rel="stylesheet" href="style.css">
</head>

style.css File:

h1 {
  color: red;
}

Recommended Method

External CSS is recommended in real projects because it keeps the code organized, allows styles to be reused across multiple pages, and makes maintenance easier.
## Problem does CSS solve:
HTML is used to create the structure and content of a webpage,but it does not provide attractive styling. CSS solves this problem by allowing developers to add colors, fonts, spacing, layouts, and animations to web pages. It separates the design from the content, making websites easier to manage and maintain.
## Why is external CSS Preferred Over Inline CSS:
1.It keeps HTML and styling separate.
2.One CSS file can style multiple webpages.
3.It reduces code duplication.
4.It makes websites easier to maintain.
5.Changes can be made in one file and applied everywhere.

# 2 Explain CSS Selectors with examples?

CSS Selectors are used to select HTML elements and apply styles to them.
## 1. Element Selector

Selects all elements of a specific HTML tag.

CSS:

p {
  color: blue;
}

HTML:

<p>This is a paragraph.</p>

Use: When you want to style all elements of the same type.

## 2. Class Selector

Selects elements with a specific class name.

CSS:

.highlight {
  background-color: yellow;
}

HTML:

<p class="highlight">Important text</p>

Use: When the same style is needed on multiple elements.

## 3. ID Selector

Selects a unique element with a specific ID.

CSS:

#header {
  color: red;
}

HTML:

<h1 id="header">Welcome</h1>

Use: For styling one unique element on a page.

## 4. Group Selector

Applies the same style to multiple elements.

CSS:

h1, h2, p {
  font-family: Arial;
}

Use: To avoid repeating the same CSS code.

## 5. Descendant Selector

Selects elements that are inside another element (at any level).

CSS:

div p {
  color: green;
}

HTML:

<div>
  <section>
    <p>Selected paragraph</p>
  </section>
</div>

Use: To style any descendant element inside a parent.

## 6. Child Selector

Selects only direct children of an element.

CSS:

div > p {
  color: purple;
}

HTML:

<div>
  <p>Direct child</p>
  <section>
    <p>Not selected</p>
  </section>
</div>

Use: When you want to target only immediate child elements.

## 7. Universal Selector

Selects all elements on the page.

CSS:

* {
  margin: 0;
  padding: 0;
}

Use: Commonly used for resetting default browser styles.

## Class vs ID

Class	ID

Used for multiple elements	Used for one unique element
Starts with .	Starts with #
Lower specificity	Higher specificity
Can be reused many times	Should be used only once per page


Example

<p class="note">Paragraph 1</p>
<p class="note">Paragraph 2</p>

<h1 id="main-title">Website Title</h1>

## 1. Which selector has the highest specificity — class or ID?

ID selector has higher specificity than a class selector.

Example:

#title {
  color: red;
}

.title {
  color: blue;
}

The ID style will be applied.

## 2. How do you target an element that is a direct child vs any descendant?

Direct Child:

div > p

Any Descendant:

div p
## 3. Can you use the same class on multiple elements?

Yes. A class can be used on many elements.

Example:

<p class="note">Text 1</p>
<p class="note">Text 2</p>


## 4. Can you use the same ID on multiple elements?

No. An ID should be unique and used only once per page.

Example:

<h1 id="header">Title</h1>

Code Task: CSS Rules Using All Seven Selector Types

/* Universal Selector */
* {
  margin: 0;
  padding: 0;
}

/* Element Selector */
p {
  color: blue;
}

/* Class Selector */
.note {
  background-color: yellow;
}

/* ID Selector */
#header {
  color: red;
}

/* Group Selector */
h1, h2, p {
  font-family: Arial, sans-serif;
}

/* Descendant Selector */
div p {
  font-size: 18px;
}

/* Child Selector */
div > p {
  font-weight: bold;
}

# 3 What is the CSS Box Model? Explain each layer?

The CSS Box Model is the way browsers represent every HTML element as a rectangular box .It determines how much space an element occupies on a webpage.
The CSS Box Model has four layers:

+---------------------+
|       Margin        |
|  +---------------+  |
|  |    Border     |  |
|  | +-----------+ |  |
|  | |  Padding  | |  |
|  | | +-------+ | |  |
|  | | |Content| | |  |
|  | | +-------+ | |  |
|  | +-----------+ |  |
|  +---------------+  |
+---------------------+


## 1. Content (Innermost Layer)

The content area contains the actual text, images, or other content of an element.

Example:

<p>Hello World</p>

The text "Hello World" is the content.

Controls:

Width

Height

Text

Images


Answer: The content layer is the innermost part of the box model.

## 2. Padding

Padding is the space between the content and the border.

It creates internal spacing inside the element.

Example:

padding: 20px;

This adds 20px of space around the content.

Answer: Padding is inside the border.

## 3. Border

The border surrounds the padding and content.

It defines the visible outline of the element.

Example:

border: 2px solid black;

Controls:

Border width

Border style

Border color

## 4. Margin (Outermost Layer)

The margin is the space outside the border.

It creates distance between the element and other elements.

Example:

margin: 16px;

This adds 16px of space around the element.

Answer: Margin is the outermost layer of the box model.


## box-sizing Property

The box-sizing property controls how the browser calculates an element's total width and height.


## 1. content-box (Default)

box-sizing: content-box;

In this mode:

Total Width =
Width + Padding + Border

Example:

width: 300px;
padding: 20px;
border: 2px solid;

Total width becomes:

300 + 40 + 4 = 344px

## 2. border-box

box-sizing: border-box;

In this mode:

Width includes:
Content + Padding + Border

If width is 300px:

Total Width = 300px

The browser automatically adjusts the content area.

Answer:

Yes, with border-box, the width includes padding and border.

## Which One is Used in Professional Projects?

Most professional web developers use:

box-sizing: border-box;

because it makes layouts easier to manage and prevents unexpected sizing issues.

A common practice is:

* {
  box-sizing: border-box;
}

Important Questions

## 1. Which layer is the innermost?

Content

## 2. Padding is inside or outside the border?

Inside the border

## 3. What does margin: 0 auto do to a block element?

margin: 0 auto;

Top and bottom margin = 0

Left and right margins = auto


This horizontally centers a block element that has a specified width.

Example:

.box {
  width: 300px;
  margin: 0 auto;
}

The box will appear centered on the page.

## 4. With border-box, does width include padding?

Yes. Width includes both padding and border.

Code Task

Write a CSS rule for a box with:

Width = 300px

Padding = 20px

Border = 2px solid

Margin = 16px

box-sizing = border-box


.box {
  width: 300px;
  padding: 20px;
  border: 2px solid black;
  margin: 16px;
  box-sizing: border-box;
}
# 4 Explain CSS Colors. What are the different ways to define a color?

 CSS colors are used to change the color of text, backgrounds, borders, and other elements on a webpage. CSS provides five main color formats:

## 1. Named Colors

CSS includes predefined color names.

color: orange;

Example: red, blue, green, orange, black


## 2. HEX (Hexadecimal)

HEX colors start with # followed by six hexadecimal digits.

color: #F97316;

First two digits = Red

Next two digits = Green

Last two digits = Blue


Most commonly used by developers because it is short and easy to read.

## 3. RGB (Red, Green, Blue)

Defines colors using values from 0–255.

color: rgb(249, 115, 22);

Red = 249

Green = 115

Blue = 22


## 4. RGBA (Red, Green, Blue, Alpha)

Same as RGB, but includes transparency.

color: rgba(249, 115, 22, 0.5);

The "A" stands for Alpha, which controls transparency.

0 = Fully transparent

1 = Fully visible

0.5 = 50% transparent


## 5. HSL (Hue, Saturation, Lightness)

Defines colors using hue, saturation, and lightness values.

color: hsl(25, 95%, 53%);

Hue = Color type

Saturation = Color intensity

Lightness = Brightness

## Difference Between opacity: 0.5 and rgba(0,0,0,0.5)

Using Opacity

.box {
  opacity: 0.5;
}

Effect:

Makes the entire element transparent.

Text, images, borders, and child elements also become transparent.

Opacity affects child elements.


Using RGBA

.box {
  background-color: rgba(0, 0, 0, 0.5);
}

Effect:

Only the color becomes transparent.

Text and child elements remain fully visible.


RGBA does NOT affect child elements.


Same Orange Color (#F97316) in All Five Formats

/* Named */
color: orange;

/* HEX */
color: #F97316;

/* RGB */
color: rgb(249, 115, 22);

/* RGBA */
color: rgba(249, 115, 22, 1);

/* HSL */
color: hsl(25, 95%, 53%);

# 5 What are CSS Units? Explain px, %, rem,em, vh, and vw?

CSS units are used to define the size of elements, text, spacing, widths, heights, and layouts. Different units behave differently because they are relative to different references.
 
 # 1.px (Pixels)
 What is it relative to?
A fixed unit representing screen pixels.

Use Case:
Borders, small icons, and precise sizing.

Example:

font-size: 16px;
width: 300px;

Advantage: Predictable size.
Disadvantage: Less flexible for responsive design and accessibility.
## 2. % (Percentage)

What is it relative to?
Relative to the parent element, not the root element.

Use Case:
Responsive widths and layouts.

Example:

width: 50%;
If the parent width is 800px, the element width becomes 400px.


## 3. rem (Root Em)

What is it relative to?
Relative to the root (html) font size.

What is 1rem equal to by default?

1rem = 16px (default browser setting).

Use Case:

Font sizes, spacing, and responsive layouts.

Example:

font-size: 1.5rem;
margin: 2rem;

If the root font size is 16px:

1rem = 16px

2rem = 32px

## 4. em

What is it relative to?

Relative to the font size of its parent element.


Use Case:

Components that should scale with their parent.


Example:

font-size: 2em;

If the parent font size is 20px:

2em = 40px

## 5. vh (Viewport Height)

What does vh stand for?

Viewport Height

What is it relative to?

The height of the browser window.

Use Case:

Full-screen sections, banners, hero sections.


Example:

height: 100vh;

This makes the element equal to the full screen height. 

## 6. vw (Viewport Width)

What is it relative to?

The width of the browser window.


Use Case:

Responsive font sizes and layouts.


Example:

width: 50vw;

If the viewport width is 1200px:

50vw = 600px


Golden Rule for CSS Units

For Font Sizes

✅ Prefer rem

font-size: 1rem;

Reason:

Better accessibility

Easier scaling across the website
 

For Widths and Layouts

✅ Prefer % (and sometimes rem for max-width)

width: 80%;
max-width: 60rem;

Reason:

Responsive on different screen sizes


For Full-Screen Sections

✅ Prefer vh

height: 100vh;

Reason:

Occupies the full viewport height


Code Task: Hero Section

.hero {
  height: 100vh;          /* Full viewport height */
  width: 100%;
  max-width: 75rem;       /* Max width using rem */
  margin: 0 auto;

  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;

  font-size: 4vw;         /* Font scales with viewport */
  padding: 2rem;
}
Short Answers

## 1. What is 1rem equal to by default?
 1rem = 16px by default in most web browsers.

## 2. % is relative to the parent or the root?
 % is relative to the parent element, not the root element.

Example:

.parent {
  width: 800px;
}

.child {
  width: 50%;
}

The child width will be 400px (50% of 800px).

## 3. vh stands for what?
👉 vh stands for Viewport Height.

1vh = 1% of the browser window's height.

100vh = 100% of the viewport height (full screen height).


Example:

.hero {
  height: 100vh;
}

## 4. Why is rem better than px for font-size in accessibility?
 rem is better because it respects the user's browser font-size settings.

If a user increases the default font size for better readability, all rem-based text scales automatically. px is a fixed unit and does not scale as well with user preferences.

Example:

font-size: 1rem;

This helps make websites more accessible and responsive for users with different visual needs.

# 6. What is CSS Specificity and how does the Cascade work?

when multiple CSS rules target the same element, the browser uses specificity and the cascade to decide which style should be applied.

## What is CSS Specificity?

Specificity is a scoring system used by the browser to determine which CSS rule has higher priority.

Specificity Scores

Selector Type	Specificity Score

Inline Style	1000
ID Selector (#id)	100
Class, Attribute, Pseudo-class (.class)	10
Element, Pseudo-element (p, div)	1
Universal Selector (*)	0


## Example

p {
  color: blue;
}

.text {
  color: green;
}

#intro {
  color: red;
}

The ID selector wins because it has the highest specificity.


## Which has higher specificity — a class or an element selector?

 A class selector has higher specificity.

Element selector = 1

Class selector = 10

## Example:

p {
  color: blue;
}

.text {
  color: green;
}

The text will be green because .text has a higher specificity score.

## What specificity score does an inline style have?

 An inline style has a specificity score of 1000.

Example:

<p style="color:red;">Hello</p>

This will override most normal CSS rules.

## What is the CSS Cascade?

The Cascade is the process the browser uses to decide which CSS rule should be applied when multiple rules affect the same element.

The cascade considers:

1. Importance (!important)

Highest priority.

2. Specificity

Higher specificity wins.

3. Source Order

If specificity is equal, the rule written last wins.

4. Inheritance

Some properties (like color and font-family) can be inherited from parent elements.


## If two rules have equal specificity, which one wins?

The rule that appears later in the stylesheet wins.

Example:

p {
  color: blue;
}

p {
  color: red;
}

Result:

Red

Because the second rule comes later.

What does !important do?

!important gives a CSS rule the highest priority.

Example:

p {
  color: blue !important;
}

#intro {
  color: red;
}

The text will be blue because !important overrides normal specificity rules.

## What does !important override?
 It overrides:

Element selectors

Class selectors

ID selectors

Most normal CSS rules


Only another !important rule with higher specificity can override it.


Why should !important be avoided?

Makes CSS difficult to maintain.

Breaks the natural cascade.

Makes debugging harder.

Leads to messy code.


Use proper specificity instead whenever possible.


---

Code Task

HTML

<p id="intro" class="text">Hello</p>

CSS

p {
  color: blue;
}

.text {
  color: green;
}

#intro {
  color: red;
}

Specificity Calculation

Selector	Score

p	1
.text	10
#intro	100


Which Color Wins?
 Red wins because #intro has the highest specificity score (100).

Output:

Hello  (Red Color)

# 7. Explain CSS Flexbox. How does it differ from block layout?

**Flexbox**

Flexbox (Flexible Box Layout) is a 1-dimensional layout system used in CSS to arrange items in a row or a column. It makes it easy to align, distribute, and space elements within a container.

Flexbox is commonly used for:

Navigation bars

Card layouts

Centering content

Responsive designs

What Does display: flex Do?

When you apply:

.container {
  display: flex;
}

the container becomes a flex container, and all its direct children become flex items.

By default:

Items are arranged in a row.

Items sit next to each other.

The container gains access to Flexbox properties.

## Difference Between Flexbox and Block Layout

Block Layout

div {
  display: block;
}

Elements appear one below another.

Each element takes the full available width.


Example:

Item 1
Item 2
Item 3


## Flexbox Layout

.container {
  display: flex;
}

Items appear in a row by default.

Easy alignment and spacing.


Example:

Item 1   Item 2   Item 3

## . Flexbox Properties

## 1. flex-direction

Controls the direction of flex items.

Row (Default)

.container {
  display: flex;
  flex-direction: row;
}

Output:

Item1 Item2 Item3

Column

.container {
  flex-direction: column;
}

Output:

Item1
Item2
Item3


## 2. justify-content

Controls alignment along the main axis.

Example:

.container {
  display: flex;
  justify-content: center;
}

Common values:

justify-content: flex-start;
justify-content: center;
justify-content: flex-end;
justify-content: space-between;
justify-content: space-around;
justify-content: space-evenly;


## 3. align-items

Controls alignment along the cross axis.

Example:

.container {
  display: flex;
  align-items: center;
}

Common values:

align-items: flex-start;
align-items: center;
align-items: flex-end;
align-items: stretch;

## 4. flex-wrap

Controls whether items should move to the next line when space runs out.

Without Wrap

flex-wrap: nowrap;

Items stay on one line.

With Wrap

flex-wrap: wrap;

Items move onto a new line when needed.

## .What does flex-wrap: wrap do?

It allows flex items to wrap onto multiple rows instead of shrinking to fit on one line.


5. gap

Adds space between flex items.

Example:

.container {
  display: flex;
  gap: 20px;
}

This creates 20px spacing between items.


6. flex: 1

Makes an item grow and take up available space.

Example:

.item {
  flex: 1;
}

## What does flex: 1 do?

It tells the item to grow and share available space equally with other flex items that also have flex: 1.

Example:

.item {
  flex: 1;
}

Three items with flex: 1 will each take one-third of the container width.

## How to Center an Element Horizontally and Vertically

.container {
  display: flex;
  justify-content: center;
  align-items: center;
}

This is one of the most common uses of Flexbox.

Real-World Use Cases of Flexbox

1. Navigation Bar

Logo on the left

Links on the right

Vertically aligned


Flexbox makes this very easy.

2. Card Layout

Product cards

Blog cards

User profile cards


Flexbox helps distribute cards evenly and responsively.

Code Task: Flexbox Navbar

HTML

<nav class="navbar">
  <div class="logo">MyLogo</div>

  <div class="nav-links">
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Services</a>
    <a href="#">Contact</a>
  </div>
</nav>

CSS

.navbar {
  display: flex;
  justify-content: space-between; /* Logo left, links right */
  align-items: center;            /* Vertical centering */

  padding: 1rem 2rem;
  background: #333;
}

.logo {
  color: white;
  font-size: 1.5rem;
  font-weight: bold;
}

.nav-links {
  display: flex;
  gap: 20px;                      /* Space between links */
}

.nav-links a {
  color: white;
  text-decoration: none;
}

# 8. What are CSS Pseudo-classes and Pseudo-elements?

Pseudo-classes and pseudo-elements allow you to style elements based on their state or create virtual content without adding extra HTML.


## Difference Between Pseudo-classes and Pseudo-elements

Pseudo-classes (:)

A pseudo-class styles an element when it is in a specific state.

Examples:

button:hover
input:focus
li:nth-child(2)
div:not(.active)

Pseudo-elements (::)

A pseudo-element styles a specific part of an element or creates virtual content.

Examples:

p::before
p::after
input::placeholder


Syntax Difference

Type	Syntax	Example

Pseudo-class	:	button:hover
Pseudo-element	::	p::before


Common Pseudo-classes

1. :hover

Applies styles when the mouse pointer is over an element.

Example:

button:hover {
  background-color: orange;
}


2. :focus

Applies styles when an input field or element receives focus.

Example:

input:focus {
  border: 2px solid blue;
}

This is commonly used in forms.

3. :nth-child()

Selects elements based on their position among siblings.

Example:

li:nth-child(2) {
  color: red;
}

Selects the second list item.

What does nth-child(2n) select?

It selects every even-numbered element.

Example:

li:nth-child(2n) {
  background: lightgray;
}

Selected items:

2nd
4th
6th
8th

## How would you style every 3rd list item?

li:nth-child(3n) {
  color: blue;
}

Selected items:

3rd
6th
9th
12th
...


4. :not()

Selects all elements except those matching the specified selector.

Example:

p:not(.special) {
  color: gray;
}

This styles all paragraphs except those with the class special.


---

Common Pseudo-elements

1. ::before

Inserts virtual content before an element.

Example:

p::before {
  content: "★ ";
}

Output:

★ Hello World


---

2. ::after

Inserts virtual content after an element.

Example:

p::after {
  content: " ✓";
}

Output:

Hello World ✓


---

3. ::placeholder

Styles placeholder text inside form fields.

Example:

input::placeholder {
  color: gray;
}

## What is the content Property Used For?

The content property is used with ::before and ::after to insert virtual content.

Example:

p::before {
  content: "Note: ";
}

Without the content property, ::before and ::after will not appear.

Does ::before Add a Real HTML Element?

❌ No.

::before creates a virtual element only for styling purposes. It does not appear in the HTML source code.


## What CSS Property is Required for ::before and ::after to Appear?

✅ The content property is required.

Example:

p::before {
  content: "*";
}

Without content, nothing will be displayed.


Code Task

HTML

<button>Submit</button>

<ul>
  <li class="featured">Item 1</li>
  <li>Item 2</li>
  <li class="featured">Item 3</li>
</ul>

<input type="text" placeholder="Enter your name">

CSS

/* Button turns orange on hover */
button:hover {
  background-color: orange;
  color: white;
}

/* Add * before featured list items */
.featured::before {
  content: "* ";
  color: red;
  font-weight: bold;
}

/* Style placeholder text grey */
input::placeholder {
  color: grey;
}

# 9. Explain CSS Transitions and Animations?

CSS allows you to create visual effects and animations without using JavaScript. These effects make websites more interactive and user-friendly.

## Difference Between Transitions and Animations

CSS Transitions

A transition creates a smooth change between two states of an element.

Example:

button {
  background: blue;
  transition: background 0.3s ease;
}

button:hover {
  background: orange;
}

The color changes smoothly when the button is hovered.

A Transition Needs a Trigger

Common triggers are:

:hover

:focus

:active

Adding/removing classes with JavaScript


Example:

button:hover {
  transform: scale(1.1);
}


CSS Animations

Animations can run automatically and do not require a trigger.

They use @keyframes to define multiple stages.

Example:

@keyframes fadeIn {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}


Transition Shorthand

Syntax:

transition: property duration timing-function delay;

Example:

transition: transform 0.3s ease 0s;

Components

Property	Description

property	CSS property to animate
duration	How long the animation takes
timing-function	Speed curve
delay	Time before animation starts



Timing Functions

1. ease

Starts slow, speeds up, then slows down.

transition-timing-function: ease;

Most commonly used.


2. ease-in

Starts slowly and speeds up.

transition-timing-function: ease-in;


---

3. ease-out

Starts quickly and slows down.

transition-timing-function: ease-out;


4. linear

Constant speed throughout.

transition-timing-function: linear;


## Can You Have Multiple Transitions on One Element?

✅ Yes.

Example:

.card {
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease,
    background-color 0.3s ease;
}

Multiple properties can animate at the same time.


@keyframes

@keyframes defines the stages of an animation.

Example:

@keyframes slideUp {
  from {
    transform: translateY(50px);
  }

  to {
    transform: translateY(0);
  }
}

Animation Shorthand

Syntax:

animation:
  name
  duration
  timing-function
  delay
  iteration-count
  direction
  fill-mode;

Example:

animation: fadeIn 1s ease 0s 1 normal forwards;


## What Does animation-fill-mode: forwards Do?

animation-fill-mode: forwards;

It keeps the element in its final animated state after the animation ends.

Without forwards, the element returns to its original state.

## What Does animation-iteration-count: infinite Do?

animation-iteration-count: infinite;

The animation repeats forever.

Example:

animation: spin 2s linear infinite;

## Why Prefer transform and opacity?

Good Properties to Animate

transform
opacity

These are handled efficiently by the browser and usually use GPU acceleration.

Avoid Animating

width
height
margin
padding
top
left

These properties force the browser to recalculate layout and repaint elements.

## Why is Animating transform Faster than Animating width?

Transform

transform: translateY(-10px);

Does not affect page layout.

Uses GPU acceleration.

Smoother performance.


Width

width: 300px;

Changes the layout.

Forces reflow and repaint.

More expensive for the browser.


Therefore, transform animations are usually faster and smoother than width animations.

Code Task

HTML

<div class="card">
  <h3>Product Card</h3>
  <p>This card fades in and lifts on hover.</p>
</div>

CSS

/* Card */

.card {
  width: 300px;
  padding: 20px;
  background: white;
  border-radius: 10px;

  /* Smooth hover effects */
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;

  /* Page load animation */
  animation: fadeUp 0.8s ease forwards;
}

/* Hover Effect */

.card:hover {
  transform: translateY(-10px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}

/* Keyframes */

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

# 10. What is Responsive Web Design? Explain Media Queries, CSS Variables, and Mobile-First approach?

Responsive Web Design (RWD) is a web design approach that ensures websites look and function well on all devices, including mobile phones, tablets, laptops, and desktops.

The three key concepts are:

1. Media Queries


2. Mobile-First Design


3. CSS Variables (Custom Properties)


Part A — Media Queries

## What is a Media Query?

A media query is a CSS feature that applies styles only when specific conditions are met, such as screen width, height, or device type.

Syntax

@media (condition) {
  /* CSS Rules */
}

Example:

@media (min-width: 768px) {
  body {
    font-size: 18px;
  }
}

The styles inside the media query will only apply when the screen width is 768px or larger.

Standard Industry Breakpoints

Device	Breakpoint

Mobile	0px – 767px
Tablet	768px – 1023px
Laptop	1024px – 1439px
Desktop	1440px and above


Examples:

/* Tablet */
@media (min-width: 768px) { }

/* Laptop/Desktop */
@media (min-width: 1024px) { }

/* Large Desktop */
@media (min-width: 1440px) { }

Part B — Mobile-First Approach

## What is Mobile-First?

Mobile-first means designing and writing CSS for mobile devices first, then progressively enhancing the design for larger screens.

Example:

/* Mobile Styles */

.container {
  width: 100%;
}

/* Tablet */

@media (min-width: 768px) {
  .container {
    width: 80%;
  }
}

## Why is Mobile-First the Industry Standard?

Advantages

Better performance on mobile devices.

Cleaner and more maintainable CSS.

Most users browse on mobile devices.

Progressive enhancement is easier.


Mobile-First vs Desktop-First

Mobile-First

Uses:

min-width

Example:

@media (min-width: 768px)

Start with mobile styles and add features for larger screens.


Desktop-First

Uses:

max-width

Example:

@media (max-width: 768px)

Start with desktop styles and remove features for smaller screens.


## In Mobile-First, Do You Use min-width or max-width?
 min-width

Example:

@media (min-width: 768px)


Part C — CSS Variables (Custom Properties)

What are CSS Variables?

CSS Variables are reusable values stored in custom properties.

They help maintain consistency and make themes easier to manage.

Defining Variables in :root

:root {
  --primary-color: #2563eb;
  --font-size-base: 1rem;
  --spacing-md: 1rem;
}

:root represents the root HTML element and makes variables available globally.



Using Variables with var()

button {
  background-color: var(--primary-color);
}



## Difference Between var(--color) and var(--color, fallback)

Without Fallback

color: var(--text-color);

If the variable doesn't exist, the style fails.

With Fallback

color: var(--text-color, black);

If --text-color is missing, the browser uses black.


## Can JavaScript Read and Change CSS Variables?

 Yes.

Read Variable:

getComputedStyle(document.documentElement)
  .getPropertyValue("--primary-color");

Change Variable:

document.documentElement.style.setProperty(
  "--primary-color",
  "red"
);


Dark Mode with CSS Variables

Dark mode becomes easy because only variable values need to change.

Example:

:root {
  --bg-color: white;
  --text-color: black;
}

[data-theme="dark"] {
  --bg-color: #121212;
  --text-color: white;
}

All elements using these variables update automatically.


What Does @media (prefers-color-scheme: dark) Do?

@media (prefers-color-scheme: dark) {
  body {
    background: black;
    color: white;
  }
}

It automatically applies dark mode styles when the user's operating system is set to dark mode.

## Code Task

CSS File

/* =========================
   Design System
========================= */

:root {
  /* Colors */
  --primary-color: #2563eb;
  --secondary-color: #f97316;

  --bg-color: #ffffff;
  --text-color: #222222;

  /* Typography */
  --font-size-base: 1rem;
  --font-size-lg: 1.25rem;
  --font-size-xl: 2rem;

  /* Spacing */
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 2rem;
}

/* =========================
   Dark Theme
========================= */

[data-theme="dark"] {
  --bg-color: #121212;
  --text-color: #f5f5f5;
}

/* =========================
   Base Styles (Mobile First)
========================= */

body {
  background: var(--bg-color);
  color: var(--text-color);

  font-size: var(--font-size-base);
  padding: var(--space-md);
}

.container {
  width: 100%;
  padding: var(--space-md);
}

/* =========================
   Tablet
========================= */

@media (min-width: 768px) {

  .container {
    max-width: 720px;
    margin: auto;
  }

  body {
    font-size: 1.1rem;
  }
}

/* =========================
   Desktop
========================= */

@media (min-width: 1024px) {

  .container {
    max-width: 960px;
  }

  body {
    font-size: 1.2rem;
  }
}

#   C S S - T h e o r y  
 