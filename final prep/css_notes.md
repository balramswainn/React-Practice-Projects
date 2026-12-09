# CSS INTERVIEW PREPARATION – COMPLETE NOTES

**Target:** React / Full Stack Developer Interview

**Level:** Fundamentals to 3–3.5 years expected technical depth

**Focus:** Frequently asked questions, scenario-based questions, practical coding, debugging and modern CSS best practices.

## CATEGORY A – MOST IMPORTANT INTERVIEW QUESTIONS

### 1. CSS Fundamentals

#### Q1. What is CSS?

CSS (Cascading Style Sheets) is used to control the presentation and layout of HTML elements, including colors, spacing, typography, positioning and responsive design.

#### Q2. What are the different ways to apply CSS?

There are three main ways:

1. **Inline CSS:** Applied directly to an HTML element.

```
<h1 style="color: red;">Hello</h1>

```

2. **Internal CSS:** Written inside a `<style>` element.

```
<style>
  h1 {
    color: red;
  }
</style>

```

3. **External CSS:** Written in a separate `.css` file and linked to HTML.

```
<link rel="stylesheet" href="style.css">

```

External CSS is generally preferred for maintainability and reusability.

#### Q3. What is a CSS selector?

A selector targets HTML elements to which CSS styles should be applied.

```
/* Element selector */
p {
  color: red;
}
 
/* Class selector */
.card {
  padding: 20px;
}
 
/* ID selector */
#header {
  background: black;
}

```

#### Q4. What are the different types of CSS selectors?

* Universal selector: `*`

* Element selector: `p`

* Class selector: `.card`

* ID selector: `#header`

* Grouping selector: `h1, p`

* Descendant selector: `.container p`

* Child selector: `.container > p`

* Adjacent sibling: `h1 + p`

* General sibling: `h1 ~ p`

* Attribute selector: `input[type="text"]`

#### Q5. What is the difference between class and ID?

**Class:**

* Can be reused on multiple elements.

* Selected using `.`.

* Commonly used for styling reusable components.

**ID:**

* Should be unique within a document.

* Selected using `#`.

* Commonly used for unique identification and fragment navigation.

#### Q6. What is the difference between CSS properties and values?

A property defines what aspect should be styled, and a value defines how it should be styled.

```
p {
  color: red;
}

```

`color` is the property and `red` is the value.

#### Q7. What is a CSS rule?

A CSS rule consists of a selector and a declaration block containing property-value declarations.

```
.card {
  background-color: white;
  padding: 20px;
}

```

#### Q8. What is CSS inheritance?

Inheritance means some CSS properties automatically pass their computed values from a parent element to its descendants.

Examples commonly inherited:

* `color`

* `font-family`

* `font-size`

* `line-height`

Properties generally not inherited:

* `margin`

* `padding`

* `border`

* `width`

#### Q9. What is the difference between inherited and non-inherited properties?

Inherited properties pass values from parent to child by default.
Non-inherited properties use their initial or otherwise determined value unless explicitly set.

Example:

```
.parent {
  color: red;
  border: 1px solid black;
}

```

The child generally inherits the red text color, but not the parent's border.

#### Q10. What are CSS comments?

Comments explain CSS code and are ignored by the browser.

```
/* This is a CSS comment */

```

### 2. CSS Cascade, Specificity and Inheritance

#### Q11. What is CSS specificity?

Specificity is the weight assigned to selectors. It helps determine which CSS declaration wins when competing rules target the same element in the relevant cascade context.

Basic specificity format:
`ID - CLASS - ELEMENT`

Examples:

```
p { color: red; }                 /* 0-0-1 */
.text { color: blue; }            /* 0-1-0 */
#heading { color: green; }        /* 1-0-0 */

```

An ID selector has higher specificity than a class selector, which has higher specificity than an element selector.

#### Q12. What is the specificity order?

From highest to lowest, for author CSS in the same origin and layer:

1. Inline styles (`style="..."`)

2. ID selectors (`#id`)

3. Classes, attributes, pseudo-classes (`.card`, `[type="text"]`, `:hover`)

4. Elements and pseudo-elements (`p`, `::before`)

The universal selector `*` and combinators (`>`, `+`, `~`) add zero specificity.

Special pseudo-classes:

* `:where()` always adds 0 specificity.

* `:is()` and `:not()` take the specificity of their most specific argument.

* `:has()` also takes the specificity of its most specific argument.

```
:where(.card) p { }   /* 0-0-1 */
:is(.card, #box) p { } /* 1-0-1 */

```

**Important:** Specificity is not the first step of the cascade. Origin, importance and cascade layers are compared first.

#### Q13. What is the difference between !important and specificity?

* Specificity compares competing selectors within the relevant cascade context.

* `!important` changes the priority of a declaration in the cascade.

Example:

```
p {
  color: red !important;
}
 
#text {
  color: blue;
}

```

The paragraph will be red because the important declaration takes priority over the normal declaration.

Avoid unnecessary `!important` because it makes CSS harder to maintain.

#### Q14. What happens when two selectors have equal specificity?

When the competing declarations have the same cascade priority and specificity, later source order generally wins, assuming the same scoping proximity.

```
p {
  color: red;
}
 
p {
  color: blue;
}

```

The paragraph becomes blue.

#### Q15. What is the CSS cascade?

The cascade is the process by which the browser decides which CSS declaration should apply when multiple rules target the same element and property.

Important factors include:

* Relevance.

* Origin and importance.

* Cascade layer precedence.

* Specificity.

* Scoping proximity.

* Source order.

#### Q16. What is inherit?

It forces an element to take the computed value of a property from its parent.

```
.child {
  color: inherit;
}

```

#### Q17. What is initial?

It resets a property to its initial value defined by CSS.

```
.child {
  color: initial;
}

```

#### Q18. What is unset?

It behaves like:

* `inherit` for inherited properties.

* `initial` for non-inherited properties.

#### Q19. What is revert?

It rolls a property back to the value determined by the previous cascade origin or user-agent styling, rather than simply using its initial value.

#### Q20. What are CSS cascade layers?

Cascade layers organize styles into priority groups and help manage conflicts between CSS from different sources.

```
@layer reset, base, components, utilities;
 
@layer base {
  body {
    margin: 0;
  }
}
 
@layer components {
  .card {
    padding: 20px;
  }
}

```

For normal declarations, later declared layers have higher priority than earlier layers. Normal unlayered author styles generally outrank layered author styles.

Useful for large applications and third-party CSS management.

### 3. CSS Box Model

#### Q21. What is the CSS box model?

The CSS box model describes how an element's dimensions are calculated.

It consists of four parts:

1. Content

2. Padding

3. Border

4. Margin

Example:

```
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}

```

With default `content-box`:
Total element width excluding margin:
`200 + 40 + 10 = 250px`.
Including horizontal margins, the space occupied is `270px`.

#### Q22. What is the difference between content-box and border-box?

**content-box:**

* Width applies only to content.

* Padding and border are added outside the declared width.

**border-box:**

* Width includes content, padding and border.

* Easier to manage layouts.

```
*,
*::before,
*::after {
  box-sizing: border-box;
}

```

This is a common global CSS reset.

#### Q23. What is the difference between margin and padding?

**Margin:**

* Space outside an element's border.

* Separates elements from one another.

* Can be negative.

**Padding:**

* Space between content and border.

* Increases the space inside an element.

* Cannot be negative.

#### Q24. What is margin collapsing?

Margin collapsing occurs when certain vertical margins of block-level elements combine into a single margin rather than being added together.
When the vertical margins of adjacent block-level boxes in normal flow touch, they combine into a single margin. The larger one wins.

```
.box1 { margin-bottom: 30px; }
.box2 { margin-top: 20px; }
/* Gap = 30px, not 50px */

```

It also happens between a parent and its first/last child if there is no padding, border or content separating them.

It does NOT happen:

* For horizontal margins.

* For flex items and grid items.

* When the parent creates a new block formatting context (for example `overflow: hidden`, `display: flow-root`, or `display: flex`).

#### Q25. What is box-sizing: border-box?

It makes the declared width and height include content, padding and border.
It helps create predictable layouts and avoids manually calculating extra padding and border dimensions.

### 4. Display Property

#### Q26. What is the CSS display property?

The display property controls how an element participates in layout.

Common values:

* `block`

* `inline`

* `inline-block`

* `flex`

* `grid`

* `none`

#### Q27. What is the difference between block and inline?

**Block:**

* Starts on a new line in normal flow.

* Generally takes available width.

* Width and height can be set.

**Inline:**

* Flows within the current line.

* Width and height generally do not control its layout like block elements.

* Vertical margins and padding do not affect surrounding line layout in the same way as block elements.

#### Q28. What is the difference between inline and inline-block?

**inline:**

* Flows within text.

* Width and height generally do not apply as expected.

**inline-block:**

* Flows inline with surrounding content.

* Supports explicit width and height.

* Supports padding and margins.

#### Q29. What is display: none?

It removes the element from the layout and makes it unavailable to the accessibility tree in typical browser behavior.

#### Q30. What is the difference between display: none and visibility: hidden? Opacity: 0?

**display: none:**

* Element is removed from layout.

* Takes no layout space.

**visibility: hidden:**

* Element is invisible.

* Its layout space remains reserved.

| Property | Takes layout space | Clickable | Accessible to screen eaders | 
| ----- | ----- | ----- | ----- | 
| Display: none | No | No | No | 
| visibility: hidden | Yes | No | No | 
| opacity: 0 | Yes | Yes | Yes | 

`opacity: 0` is the classic trap. The element is invisible but still receives clicks and is still read by screen readers.

### 5. CSS Positioning and Z-index

#### Q31. What is the position property?

It controls how an element is positioned in the document.

Five common values:

* `static`

* `relative`

* `absolute`

* `fixed`

* `sticky`

#### Q32. Explain static positioning.

`static` is the default position value.
The element follows normal document flow. Top, right, bottom, left and z-index do not control its position in the usual way.

#### Q33. Explain relative positioning.

The element remains in normal document flow but can be visually offset relative to its original position.

```
.box {
  position: relative;
  top: 10px;
  left: 20px;
}

```

Its original layout space remains reserved.

#### Q34. Explain absolute positioning.

An absolutely positioned element is removed from normal document flow and positioned relative to its nearest positioned ancestor, or the initial containing block if no suitable ancestor exists.

```
.parent {
  position: relative;
}
 
.child {
  position: absolute;
  top: 0;
  right: 0;
}

```

#### Q35. Explain fixed positioning.

A fixed element is removed from normal flow and is generally positioned relative to the viewport.
It normally stays in the same screen position while scrolling.

**Note:** Certain containing-block properties on ancestors, such as transforms, can change its containing block.

#### Q36. Explain sticky positioning.

Sticky positioning behaves like relative positioning until the specified scroll threshold is reached, after which the element sticks within its scroll container and containing block.

```
.header {
  position: sticky;
  top: 0;
}

```

It needs a non-auto inset value on the axis where it should stick.

#### Q37. What is the difference between absolute and relative positioning?

* **Relative:** Element stays in normal flow and keeps its original space.

* **Absolute:** Element is removed from normal flow and does not reserve its original layout space.

#### Q38. What is z-index?

`z-index` controls the stacking order of positioned elements and applicable flex/grid items.

```
.modal {
  position: fixed;
  z-index: 1000;
}

```

A higher `z-index` generally appears above a lower one within the same stacking context.

#### Q39. What is a stacking context?

A stacking context is an independent layering group.
Children are stacked relative to each other inside it, and the whole group is then stacked as one unit in its parent context.

Common ways to create one:

* Positioned element (`relative`, `absolute`) with a non-auto `z-index`.

* `position: fixed` or `sticky`.

* `opacity` less than 1.

* `transform`, `filter` or `perspective` other than `none`.

* Flex or grid item with a non-auto `z-index`.

* `isolation: isolate` (the clean, intentional way to create one).

A child cannot escape its parent's stacking context, no matter how large its `z-index` is.

### 6. Flexbox

#### Q40. What is Flexbox?

Flexbox is a one-dimensional CSS layout system used to arrange elements in a row or column.
It is useful for navigation bars, alignment, buttons and component layouts.

```
.container {
  display: flex;
}

```

#### Q41. What are the main Flexbox properties?

**Parent/container properties:**

* `display`

* `flex-direction`

* `justify-content`

* `align-items`

* `align-content`

* `flex-wrap`

* `gap`

**Child/item properties:**

* `flex`

* `flex-grow`

* `flex-shrink`

* `flex-basis`

* `align-self`

* `order`

#### Q42. What is the difference between justify-content and align-items?

* `justify-content` aligns items along the main axis.

* `align-items` aligns items along the cross axis.

The direction of these axes depends on `flex-direction`.

#### Q43. What is the difference between row and column?

* `flex-direction: row` arranges items horizontally along the main axis.

* `flex-direction: column` arranges items vertically along the main axis.

#### Q44. What is flex-wrap?

It controls whether flex items stay on one line or wrap onto multiple lines.

```
.container {
  display: flex;
  flex-wrap: wrap;
}

```

#### Q45. What is the difference between align-items and align-content?

* `align-items` aligns items within each flex line on the cross axis.

* `align-content` distributes multiple flex lines along the cross axis.

**Correction:** `align-content` has no effect on a single-line flex container (`flex-wrap: nowrap`). A container with `flex-wrap: wrap` is multi-line, so `align-content` can still apply to it even if the items happen to fit on one line.

#### Q46. What is flex-grow?

It defines how flex items can grow to consume available positive free space.

```
.item {
  flex-grow: 1;
}

```

#### Q47. What is flex-shrink?

It defines how flex items shrink when there is insufficient space.
Default value is generally 1.

#### Q48. What is flex-basis?

It defines an item's initial main-size before free space is distributed.

```
.item {
  flex-basis: 200px;
}

```

#### Q49. What is the flex shorthand?

`flex` combines `flex-grow`, `flex-shrink` and `flex-basis`.

```
.item { flex: 1 1 200px; }

```

Common shorthands (frequently asked):

| Shorthand | Expands to | Meaning | 
| ----- | ----- | ----- | 
| flex: 1 | 1 1 0% | Share space equally | 
| flex: auto | 1 1 auto | Grow and shrink from content size | 
| flex: none | 0 0 auto | Fixed, no grow or shrink | 

#### Q50. What is the difference between gap and margin in Flexbox?

* `gap` creates spacing between flex items.

* `margin` creates space around individual elements and can affect outer edges.

`gap` is usually cleaner for consistent spacing between items.

### 7. CSS Grid

#### Q51. What is CSS Grid?

CSS Grid is a two-dimensional layout system used to arrange elements across rows and columns.

```
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

```

#### Q52. What is the difference between Flexbox and Grid?

**Flexbox:**

* One-dimensional layout.

* Focuses on a row or column at a time.

* Useful for navigation bars and component alignment.

**Grid:**

* Two-dimensional layout.

* Handles rows and columns together.

* Useful for dashboards, page layouts and product grids.

#### Q53. What is the fr unit?

`fr` is a fraction of the available free space in a Grid container.

```
grid-template-columns: 1fr 2fr;

```

**Trap:** `1fr` really means `minmax(auto, 1fr)`. Long content (a wide table, long text, an image) can push the column wider than expected and cause overflow.

**Fix:**

```
grid-template-columns: 250px minmax(0, 1fr);

```

#### Q54. What is repeat()?

It repeats a track definition in Grid.

```
grid-template-columns: repeat(3, 1fr);

```

Creates three equal fractional columns.

#### Q55. What is minmax()?

It defines a minimum and maximum size for a grid track.

```
grid-template-columns: repeat(3, minmax(200px, 1fr));

```

#### Q56. What is the difference between auto-fit and auto-fill?

Both create repeated grid tracks that can fit within available space.

* `auto-fill` keeps available empty tracks in the grid.

* `auto-fit` collapses empty tracks after placement, allowing occupied tracks to expand.

Example:

```
.grid {
  display: grid;
  grid-template-columns:
    repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

```

This is useful for responsive product grids.

#### Q57. What is grid-template-columns?

It defines the column track sizes in a grid.

```
grid-template-columns: 200px 1fr 1fr;

```

#### Q58. What are grid-column and grid-row?

They define where a grid item starts and ends across grid lines.

```
.item {
  grid-column: 1 / 3;
  grid-row: 1 / 2;
}

```

### 8. Responsive Web Design

#### Q59. What is responsive web design?

Responsive design means building websites that adapt to different screen sizes and device conditions.

It uses:

* Flexible layouts.

* Media queries.

* Relative units.

* Responsive images.

* Flexbox and Grid.

#### Q60. What is mobile-first design?

Mobile-first means designing the default layout for smaller screens and progressively enhancing it for larger screens.

```
.card {
  width: 100%;
}
 
@media (min-width: 768px) {
  .card {
    width: 50%;
  }
}

```

#### Q61. What is a media query?

A media query applies CSS conditionally based on viewport or device characteristics.

```
@media (max-width: 768px) {
  .container {
    flex-direction: column;
  }
}

```

#### Q62. What are breakpoints?

Breakpoints are viewport or container sizes at which a responsive layout changes.
They should be chosen based on where the content or layout needs adjustment, not only on specific device names.

#### Q63. What is the difference between min-width and max-width?

* `min-width`: Applies styles when the viewport is at least the specified width.

* `max-width`: Applies styles when the viewport is at most the specified width.

#### Q64. What is the difference between px, rem and em?

* `px`: CSS pixel, a fixed length.

* `rem`: relative to the root (`html`) font size.

* `em`: relative to the element's own computed font size (for `font-size` itself, relative to the parent's).

Why `rem` is preferred for font sizes and spacing: it respects the user's browser font-size setting, which is an accessibility benefit. Pixel values do not scale with that setting.

#### Q65. What is the difference between %, vw and vh?

* `%`: Relative to a property-specific reference, often a parent or containing block.

* `vw`: Relative to viewport width.

* `vh`: Relative to the viewport height.

#### Q66. What is clamp()?

`clamp(min, preferred, max)` gives a value that stays between a minimum and a maximum.

```
.heading {
  font-size: clamp(1.5rem, 1rem + 2vw, 3rem);
}

```

**Accessibility note:** Do not use a pure `vw` preferred value (such as `4vw`) for text. It does not respond properly to browser zoom. Mix a `rem` base with `vw`, as above.

#### Q67. What are min() and max()?

They return the smallest or largest value from the provided expressions.

```
.container {
  width: min(100% - 32px, 1200px);
}
.box {
  width: max(300px, 50%);
}

```

#### Q68. What is the difference between media queries and container queries?

* Media queries respond to viewport or device characteristics.

* Container queries respond to the size or other features of a particular container.

Container queries are useful for reusable components that may appear in different layout locations.

## CATEGORY A2 – SCENARIO-BASED QUESTIONS WITH ANSWERS

#### Scenario 1. A child element is not centering inside its parent. How would you fix it?

**Answer:**
If I need to center the child horizontally and vertically, I would use Flexbox.

```
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 300px;
}

```

`justify-content` centers along the main axis, and `align-items` centers along the cross axis.

#### Scenario 2. A website looks good on desktop but breaks on mobile. How would you debug it?

**Answer:**
I would:

1. Check the viewport meta tag in HTML.

2. Inspect fixed widths and heights.

3. Check overflowing content.

4. Inspect media queries.

5. Use responsive Flexbox or Grid layouts.

6. Check images and typography.

7. Test different viewport widths using browser developer tools.

I would avoid blindly adding breakpoints without identifying the layout problem.

#### Scenario 3. A modal has z-index: 99999 but still appears behind another element. Why?

**Answer:**
The modal may be inside a lower stacking context.
A child cannot escape its parent's stacking context regardless of how large its `z-index` is.
I would inspect ancestor elements for properties such as `transform`, `opacity`, `filter` or positioned `z-index`.
For application modals, rendering through a portal near the document root or using the native dialog/top-layer mechanism can help.

#### Scenario 4. A sticky header is not sticking. What could be the reason?

**Answer:**
I would check:

1. The element has an inset value such as `top: 0`.

2. No ancestor has `overflow: hidden`, `auto` or `scroll`. That ancestor becomes the scroll container.

3. The parent is tall enough for the element to move within.

4. If the element is in a flex or grid container, `align-items: stretch` (the default) makes it as tall as its parent, leaving no room to stick. Fix with `align-self: start`.

```
.sidebar {
  position: sticky;
  top: 20px;
  align-self: start;
}

```

#### Scenario 5. Flexbox items are shrinking unexpectedly. How would you fix it?

**Answer:**
Flex items have a default `flex-shrink` value of 1.
If an item should not shrink, I can use:

```
.item {
  flex-shrink: 0;
}

```

I would also inspect the available container width and item basis.

#### Scenario 6. A product grid should automatically show more or fewer columns depending on available space. How would you implement it?

**Answer:**
I would use CSS Grid with `auto-fit` and `minmax()`.

```
.products {
  display: grid;
  grid-template-columns:
    repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

```

This allows the grid to adapt without manually writing many breakpoints.

#### Scenario 7. A child element has width: 100%, but it overflows its parent. Why?

**Answer:**
If the element uses `content-box`, padding and border are added outside its declared width.
I would use:

```
* {
  box-sizing: border-box;
}

```

I would also check for fixed minimum widths, margins and overflowing child content.

#### Scenario 8. A page has unwanted horizontal scrolling on mobile. How would you find the issue?

**Answer:**
I would inspect elements that exceed the viewport width.

Common causes:

* Fixed-width containers.

* Large images.

* Long unbreakable text.

* Negative margins.

* Grid or Flexbox minimum sizing.

* Absolutely positioned elements.

I would fix the overflowing element instead of blindly hiding overflow on the entire page.

#### Scenario 9. Two CSS rules target the same element, but the expected color is not applied. What would you check?

**Answer:**
I would inspect the browser's computed styles and check:

1. Whether the selector matches.

2. Cascade origin and importance.

3. Cascade layer priority.

4. Specificity.

5. Source order and scope.

I would avoid immediately adding `!important`.

#### Scenario 10. A reusable card looks different depending on where it is placed. How would you handle this?

**Answer:**
I would consider container queries instead of depending only on viewport media queries.

```
.card-wrapper {
  container-type: inline-size;
}
 
@container (width > 500px) {
  .card {
    display: grid;
    grid-template-columns: 1fr 2fr;
  }
}

```

The component adapts to the space available in its own container.

#### Scenario 11. A page's animations are causing performance issues. What would you do?

**Answer:**
I would:

* Reduce unnecessary animations.

* Prefer `transform` and `opacity` for animations where suitable.

* Avoid repeatedly animating layout-affecting properties such as `width`, `height` and `margin`.

* Check performance using browser developer tools.

* Respect the user's reduced-motion preference.

```
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

```

In production, apply reduced-motion handling carefully to avoid breaking essential interactions.

#### Scenario 12. A website's content shifts while images are loading. How would you reduce layout shift?

**Answer:**
I would reserve image space using explicit dimensions or aspect ratio.

```
.product-image {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}

```

This helps prevent unexpected layout movement.

#### Scenario 13. An element is not shrinking inside a flex container even though flex-shrink is 1. Why?

**Answer:**
The default `min-width: auto` on flex items can prevent them from shrinking below their min-content size.
I would try:

```
.flex-child {
  min-width: 0;
}

```

I would also check for unbreakable content and fixed widths.

#### Scenario 14. You need a sidebar that stays visible while the user scrolls. Which positioning would you use?

**Answer:**
I would use `position: sticky` if the sidebar should stay within its parent section.

```
.sidebar {
  position: sticky;
  top: 20px;
  align-self: start; /* needed inside flex/grid */
}

```

I would use `position: fixed` only if it must stay pinned to the viewport regardless of its parent.

## CATEGORY B – IMPORTANT CONCEPTS TO REMEMBER

### 1. Pseudo-classes

Pseudo-classes select elements based on their state or position.

Examples:

```
button:hover {
  background: blue;
}
 
input:focus {
  border-color: blue;
}
 
li:first-child {
  color: red;
}
 
li:last-child {
  color: green;
}
 
li:nth-child(2) {
  color: orange;
}
 
input:checked {
  accent-color: green;
}
 
input:disabled {
  opacity: 0.5;
}

```

Important pseudo-classes:

* `:hover`

* `:focus`

* `:focus-visible`

* `:active`

* `:first-child`

* `:last-child`

* `:nth-child()`

* `:not()`

* `:is()`

* `:where()`

* `:has()`

* `:checked`

* `:disabled`

* `:required`

### 2. Pseudo-elements

Pseudo-elements style a specific part of an element or create generated content.

Examples:

```
p::first-letter {
  font-size: 30px;
}
 
p::first-line {
  color: blue;
}
 
.box::before {
  content: "★";
}
 
.box::after {
  content: "!";
}
 
input::placeholder {
  color: gray;
}
 
::selection {
  background: yellow;
}

```

Difference:

* **Pseudo-class:** Selects an element based on its state or position.

* **Pseudo-element:** Targets a specific part of an element or generated content.

### 3. Attribute Selectors

They target elements based on attributes.

```
input[type="email"] {
  border: 1px solid blue;
}
 
a[target="_blank"] {
  color: red;
}
 
[class^="btn"] {
  cursor: pointer;
}

```

### 4. Overflow

The `overflow` property controls what happens when content exceeds an element's available area.

Values:

* `visible`

* `hidden`

* `scroll`

* `auto`

* `clip`

```
.container {
  width: 300px;
  height: 200px;
  overflow: auto;
}

```

`auto` shows scrollbars when required.

### 5. Object-fit

Controls how replaced content, such as images and videos, fits inside its box.

```
img {
  width: 300px;
  height: 200px;
  object-fit: cover;
}

```

Common values:

* `cover`: Fills the box, possibly cropping content.

* `contain`: Shows the complete content, possibly leaving empty space.

* `fill`: Stretches content to fill the box.

### 6. CSS Typography

Important properties:

* `font-family`

* `font-size`

* `font-weight`

* `font-style`

* `line-height`

* `letter-spacing`

* `word-spacing`

* `text-align`

* `text-decoration`

* `text-transform`

* `text-overflow`

* `white-space`

Example:

```
.heading {
  font-family: Arial, sans-serif;
  font-size: 32px;
  font-weight: 700;
  line-height: 1.3;
  letter-spacing: 1px;
}

```

### 7. Background Properties

Important properties:

* `background-color`

* `background-image`

* `background-size`

* `background-position`

* `background-repeat`

* `background-attachment`

* `background`

Example:

```
.hero {
  background-image: url("hero.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

```

### 8. CSS Transitions

Transitions create smooth changes between property values.

```
.button {
  background: blue;
  transition: background-color 0.3s ease;
}
 
.button:hover {
  background: red;
}

```

Important properties:

* `transition-property`

* `transition-duration`

* `transition-timing-function`

* `transition-delay`

### 9. CSS Transforms

Transforms visually modify an element's position, size, rotation or skew.

```
.box {
  transform: translateX(20px);
}

```

Common functions:

* `translate()`

* `scale()`

* `rotate()`

* `skew()`

Transforms generally do not change the normal document flow.

### 10. CSS Animations

Animations allow more complex changes using keyframes.

```
@keyframes move {
  from {
    transform: translateX(0);
  }
 
  to {
    transform: translateX(100px);
  }
}
 
.box {
  animation: move 2s ease infinite alternate;
}

```

Important properties:

* `animation-name`

* `animation-duration`

* `animation-delay`

* `animation-iteration-count`

* `animation-direction`

* `animation-timing-function`

* `animation-fill-mode`

### 11. CSS Variables / Custom Properties

Custom properties allow reusable values.

```
:root {
  --primary-color: #2563eb;
  --spacing: 16px;
}
 
.button {
  background: var(--primary-color);
  padding: var(--spacing);
}

```

Benefits:

* Reusability.

* Easy theme management.

* Centralized styling.

* Easier maintenance.

### 12. CSS Functions

```
width: calc(100% - 40px);
width: min(100%, 1200px);
width: max(300px, 50%);
font-size: clamp(1.25rem, 1rem + 1vw, 3rem);

```

Remove `width: minmax(200px, 1fr);`. It is invalid CSS. `minmax()` works only inside Grid track definitions:

```
grid-template-columns: repeat(3, minmax(200px, 1fr));

```

### 13. CSS Units

| Unit | Meaning | 
| ----- | ----- | 
| px | CSS pixel | 
| % | Relative percentage | 
| em | Relative to computed font size | 
| rem | Relative to root font size | 
| vw | Viewport width | 
| vh | Viewport height | 
| svh | Small viewport height | 
| lvh | Large viewport height | 
| dvh | Dynamic viewport height | 
| fr | Fractional Grid track unit | 
| ch | Relative to the width of the "0" glyph | 
| vmin | Smaller viewport dimension | 
| vmax | Larger viewport dimension | 

### 14. CSS Shadows

```
.card {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

```

Text shadow:

```
h1 {
  text-shadow: 2px 2px 4px gray;
}

```

### 15. CSS Filters

Filters apply visual effects.

```
img {
  filter: grayscale(100%);
}

```

Common filters:

* `blur()`

* `brightness()`

* `contrast()`

* `grayscale()`

* `opacity()`

* `saturate()`

* `drop-shadow()`

### 16. BEM Naming Convention

BEM means Block, Element, Modifier.
It is a CSS naming methodology used to keep class names organized.

```
.card {}
.card__title {}
.card__button {}
.card--featured {}

```

* **Block:** Independent component.

* **Element:** Part of a block.

* **Modifier:** Variation of a block or element.

### 17. CSS Reset and Normalize

**CSS Reset:** Removes or resets browser default styling.
**Normalize:** Makes browser default styles more consistent while preserving useful defaults.

A common basic reset:

```
*,
*::before,
*::after {
  box-sizing: border-box;
}
 
body {
  m