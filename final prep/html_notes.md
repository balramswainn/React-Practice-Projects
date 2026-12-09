# HTML INTERVIEW PREPARATION – COMPLETE NOTES
**Target:** React / Full Stack Developer Interview  
**Level:** Fundamentals to 3–3.5 years expected technical depth  
**Focus:** Frequently asked questions, scenario-based questions, practical coding and real-world best practices.

---

## CATEGORY A – MOST IMPORTANT INTERVIEW QUESTIONS

### 1. HTML Fundamentals

#### Q1. What is HTML?
HTML (HyperText Markup Language) is used to structure content on web pages. It defines elements such as headings, paragraphs, images, links and forms.

#### Q2. What is an HTML tag?
A tag is markup written inside angle brackets that defines an HTML element.

Example:
```html
<p>Hello World</p>
```
Here, `<p>` is the opening tag and `</p>` is the closing tag.

#### Q3. What is an HTML element?
An HTML element generally consists of an opening tag, content and a closing tag.

Example:
```html
<h1>Welcome</h1>
```
`<h1>Welcome</h1>` is the complete element.

#### Q4. What is the difference between a tag and an element?
- **Tag:** only the markup, such as `<p>` or `</p>`.
- **Element:** the complete structure, meaning the opening tag, the content and the closing tag.
- **Attribute:** extra information written inside the opening tag.

#### Q5. What are HTML attributes?
Attributes provide additional information or configuration to HTML elements.

Example:
```html
<a href="/about" target="_blank">About</a>
```
Here, `href` and `target` are attributes.

#### Q6. What is DOCTYPE?
`<!DOCTYPE html>` tells the browser that the document uses modern HTML and should be rendered in standards mode.
```html
<!DOCTYPE html>
```
Without a proper DOCTYPE, browsers may use quirks mode, which can cause inconsistent rendering.

#### Q7. What is HTML5?
HTML5 refers to the modern generation of HTML features, including semantic elements, native audio/video, improved forms and browser APIs.

**Note:** HTML is now maintained as a continuously evolving Living Standard rather than a separately versioned HTML5 specification.

#### Q8. What is the DOM?
DOM (Document Object Model) is a tree-like representation of an HTML document.
JavaScript uses the DOM to access, modify, add or remove HTML elements.

Example:
```javascript
document.querySelector("h1").textContent = "Hello";
```

#### Q9. What is the difference between an HTML tag and an attribute?
A tag defines the element, whereas an attribute provides additional information about that element.

Example:
```html
<img src="logo.png" alt="Company Logo">
```
- `img` = element/tag name.
- `src` and `alt` = attributes.

#### Q10. What are void elements?
Void elements do not have closing tags and cannot contain child elements.

Examples:
```html
<img src="image.jpg" alt="Product">
<br>
<hr>
<input type="text">
<meta charset="UTF-8">
```

---

### 2. Semantic HTML

#### Q11. What is semantic HTML?
Semantic HTML means using HTML elements according to their meaning and purpose rather than using generic elements everywhere.

Examples:
- `<header>`
- `<nav>`
- `<main>`
- `<section>`
- `<article>`
- `<footer>`

#### Q12. Why is semantic HTML important?
1. Improves accessibility.
2. Makes code easier to understand and maintain.
3. Helps search engines understand the page structure.
4. Provides built-in browser behavior for appropriate elements.

#### Q13. What is the difference between div and section?
**div:**
- Generic container.
- Does not represent a specific semantic meaning.
- Commonly used for styling and layout.

**section:**
- Represents a thematic grouping of related content.
- Usually has a heading.

Example:
```html
<section>
  <h2>Our Services</h2>
  <p>We provide web development services.</p>
</section>
```

#### Q14. What is the difference between section and article?
**section:** Groups related content under a common theme.  
**article:** Represents self-contained content that can make sense independently, such as a blog post, news article or forum post.

#### Q15. What is the difference between strong and b?
- `<strong>` indicates that the content has strong importance.
- `<b>` draws attention to text without indicating additional importance.

#### Q16. What is the difference between em and i?
- `<em>` represents stress emphasis.
- `<i>` represents text in an alternate voice or mood, such as a technical term or foreign phrase.

#### Q17. What is the purpose of the main element?
`<main>` represents the dominant content of the document.
Generally, a page should have one visible `<main>` element representing its main content.

#### Q18. What is the purpose of the aside element?
It represents indirectly related content, such as a sidebar, related links or supplementary information.

#### Q19. What is the difference between header and head?
- `<head>` contains document metadata, title, stylesheets and other resources.
- `<header>` contains introductory content for a page or section, such as a logo, heading or navigation.

---

### 3. Forms and Input Elements

#### Q20. What is an HTML form?
A form collects user input and submits it to a server or handles it through JavaScript.

Example:
```html
<form action="/register" method="POST">
  <label for="email">Email</label>
  <input type="email" id="email" name="email" required>

  <button type="submit">Register</button>
</form>
```

#### Q21. What is the purpose of the label element?
It provides an accessible name for a form control.
It also allows users to click the label to focus or activate its associated input.
```html
<label for="username">Username</label>
<input type="text" id="username">
```

#### Q22. What is the difference between id and name?
**id:**
- Uniquely identifies an element within the document.
- Used by CSS, JavaScript and label associations.

**name:**
- Identifies form data when submitted.
- Multiple controls can share a name, such as radio buttons.

#### Q23. What is the difference between GET and POST?
**GET:**
- Commonly used to retrieve resources.
- Parameters are usually included in the URL.
- Can be bookmarked and cached under appropriate conditions.
- Should not be used for sensitive information.

**POST:**
- Commonly used to submit data or request a server-side change.
- Data is generally sent in the request body.
- Not normally bookmarked as a representation of submitted form data.

**Important:** POST is not automatically secure. HTTPS is required to protect data in transit.

#### Q24. What is the difference between disabled and readonly?
**disabled:**
- The user cannot interact with the control.
- It is not focusable.
- Its value is not included in form submission.

**readonly:**
- The user cannot edit the value.
- It is still focusable.
- Its value is included in form submission.
- It only applies to text-like controls (input types such as text, email, password, and textarea). It does not apply to checkboxes, radio buttons or select.

#### Q25. What is the required attribute?
It makes a form field mandatory before the browser allows normal form submission.
```html
<input type="email" required>
```

#### Q26. Why do we use different input types?
Different input types provide suitable controls, mobile keyboard behavior and built-in validation.

Examples:
```html
<input type="text">
<input type="email">
<input type="password">
<input type="number">
<input type="date">
<input type="checkbox">
<input type="radio">
<input type="file">
```

#### Q27. What is the difference between radio buttons and checkboxes?
- Radio buttons allow one selection from a group when they share the same name.
- Checkboxes allow independent multiple selections.

#### Q28. What is the purpose of the placeholder attribute?
It displays a short hint inside an input field.
It should not replace a proper label because placeholder text disappears when the user enters a value.

#### Q29. What is HTML form validation?
HTML provides built-in validation through attributes such as:
- `required`
- `min`
- `max`
- `minlength`
- `maxlength`
- `pattern`
- `type="email"`

Example:
```html
<input
  type="password"
  minlength="8"
  required
>
```
**Important:** Client-side validation improves user experience, but server-side validation is still necessary for security.

#### Q30. What is the difference between button types?
- **submit:** Submits the form.
- **button:** Does not submit automatically; commonly used with JavaScript.
- **reset:** Resets form controls to their initial values.

Inside a form, a button without an explicit type generally behaves as a submit button. Specify its type intentionally.

---

### 4. Links, Images and Media

#### Q31. What is the difference between absolute and relative URLs?
**Absolute URL:**
Contains the complete address.
```html
<a href="https://example.com/about">About</a>
```

**Relative URL:**
Points to a resource relative to the current document or configured base URL.
```html
<a href="/about">About</a>
```

#### Q32. What is the purpose of the alt attribute?
It provides alternative text for images.
It is useful for:
- Screen readers.
- When images fail to load.
- Accessibility.

Example:
```html
<img src="laptop.jpg" alt="Silver laptop on a desk">
```
For decorative images, use an empty alt attribute:
```html
<img src="decoration.svg" alt="">
```

#### Q33. What is the difference between alt and title?
- `alt` provides alternative text for images and is important for accessibility.
- `title` provides advisory information, often displayed as a tooltip.

Do not use `title` as a replacement for `alt`.

#### Q34. What is the purpose of target="_blank"?
It opens the linked resource in a new browsing context, usually a new tab.
```html
<a href="https://example.com"
   target="_blank"
   rel="noopener noreferrer">
  Visit Website
</a>
```
- `noopener` prevents the opened page from accessing the original page through `window.opener`.
- `noreferrer` stops the browser from sending the Referer header. It also implies `noopener`.
- Modern browsers apply `noopener` behavior to `_blank` links by default, but writing it explicitly makes the intent clear.

#### Q35. What is the picture element?
It allows browsers to choose between different image sources based on media conditions or image formats.
```html
<picture>
  <source media="(max-width: 600px)" srcset="mobile.jpg">
  <img src="desktop.jpg" alt="Mountain landscape">
</picture>
```

#### Q36. What is srcset?
`srcset` gives the browser multiple image candidates so it can choose the best one based on screen density or available width.

Pixel density (x descriptors):
```html
<img src="logo.png"
     srcset="logo.png 1x, logo@2x.png 2x"
     alt="Company logo">
```

Width descriptors (w) with sizes:
```html
<img src="photo-800.jpg"
     srcset="photo-480.jpg 480w,
             photo-800.jpg 800w,
             photo-1200.jpg 1200w"
     sizes="(max-width: 600px) 100vw, 800px"
     alt="Team working in an office"
     width="800" height="600">
```
- `w` tells the browser the actual width of each file.
- `sizes` tells the browser how wide the image will be displayed.
- `width` and `height` reserve space and prevent layout shift (CLS).

#### Q37. What is the difference between picture and srcset?
- `srcset` provides alternative image candidates for browser selection.
- `picture` provides more explicit source selection using `<source>`, including media conditions and formats.

#### Q38. How do you embed audio and video in HTML?
```html
<audio controls>
  <source src="audio.mp3" type="audio/mpeg">
</audio>

<video controls width="500">
  <source src="video.mp4" type="video/mp4">
</video>
```

#### Q39. What is an iframe?
An iframe embeds another HTML page inside the current page.
```html
<iframe
  src="https://example.com"
  title="Example website"
  loading="lazy">
</iframe>
```
For untrusted embedded content, consider the `sandbox` attribute and restrict permissions.

---

### 5. Script Loading and Browser Behavior

#### Q40. What is the difference between async and defer?
**async:**
- Downloads the script without blocking HTML parsing.
- Executes as soon as it is ready, which may interrupt parsing.
- Execution order is not guaranteed.
- Suitable for independent scripts such as analytics.

**defer:**
- Downloads while HTML is being parsed.
- Executes after parsing is complete, before `DOMContentLoaded` fires.
- Preserves order among deferred classic scripts.
- Suitable for scripts that depend on the DOM or on each other.

Both attributes have no effect on inline scripts. They only apply to external scripts.

**One-line answer:** async runs when ready, in any order. Defer runs after parsing, in order.

#### Q41. What happens if we don't use async or defer?
For a normal external classic script, the browser pauses HTML parsing while fetching and executing the script.
```html
<script src="app.js"></script>
```
This can delay page parsing and rendering.

#### Q42. What is type="module"?
It tells the browser to treat the script as a JavaScript module.

Module scripts:
- Support `import` and `export`.
- Use module scope.
- Are deferred by default.
- Use strict mode automatically.

```html
<script type="module" src="main.js"></script>
```

#### Q43. What is the difference between async and defer in one line?
Async executes as soon as the script is ready; defer executes after HTML parsing, preserving order for deferred classic scripts.

#### Q44. What is the purpose of the noscript element?
It displays fallback content when JavaScript is disabled or unsupported.
```html
<noscript>
  JavaScript is required for some features.
</noscript>
```

---

## CATEGORY A2 – SCENARIO-BASED QUESTIONS WITH ANSWERS

#### Scenario 1. A clickable div works with a mouse but not with the keyboard. How would you fix it?
**Answer:**
I would replace the div with a semantic `<button>` because buttons provide built-in keyboard accessibility, focus handling and activation behavior.
```html
<button type="button" onclick="handleClick()">
  Click Me
</button>
```
If the element navigates to another page, I would use an anchor instead.

#### Scenario 2. A form input value is missing from submitted data. What could be the reason?
**Answer:**
I would check whether the input has a `name` attribute, because the browser uses the name to include the field in form submission.
I would also check whether the field is `disabled`, because disabled controls are not submitted.
```html
<input type="text" name="username">
```

#### Scenario 3. A webpage is not displaying correctly on mobile. Which HTML metadata would you check?
**Answer:**
I would first check the viewport meta tag.
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
It tells mobile browsers to use the device's actual viewport width instead of a wider default layout viewport.
I would then inspect responsive CSS and image sizing.

#### Scenario 4. Two JavaScript files depend on each other. Would you use async or defer?
**Answer:**
I would generally use `defer` for classic scripts because deferred scripts execute in document order after HTML parsing.
```html
<script defer src="first.js"></script>
<script defer src="second.js"></script>
```
If they are ES modules, I would use proper imports and exports instead.

#### Scenario 5. An image is important for understanding the content. What should its alt attribute contain?
**Answer:**
It should contain concise descriptive text that communicates the image's relevant information in context.
```html
<img src="doctor.jpg" alt="Doctor examining a patient's eye">
```

#### Scenario 6. A page has multiple main elements. Is that correct?
**Answer:**
Generally, a document should have one visible `<main>` element representing its dominant content.
For multiple page sections, I would use `<section>`, `<article>` or other appropriate semantic elements.

#### Scenario 7. A form has inputs but no labels. What problems can this cause?
**Answer:**
Screen reader users may not understand what each input is for. Clicking the label also cannot focus the corresponding input.
I would associate labels and inputs using `for` and `id`.
```html
<label for="email">Email</label>
<input id="email" name="email" type="email">
```

#### Scenario 8. You need to build a blog page. How would you choose between article, section and div?
**Answer:**
I would use:
- `<article>` for each independent blog post.
- `<section>` for thematic content groups.
- `<div>` for generic layout or styling wrappers without semantic meaning.

Example:
```html
<main>
  <article>
    <h1>Understanding React</h1>

    <section>
      <h2>Introduction</h2>
      <p>React is a JavaScript library.</p>
    </section>
  </article>
</main>
```

---

## CATEGORY B – IMPORTANT CONCEPTS TO REMEMBER

### 1. Block vs Inline Elements
**Block elements:**
- Generally start on a new line.
- Usually take the available width by default.
Examples: `div`, `p`, `h1`, `section`.

**Inline elements:**
- Generally flow within the current line.
- Take the space required by their content.
Examples: `span`, `a`, `strong`, `em`.

**Note:** CSS can change an element's display behavior.

### 2. HTML Entities
Entities are used to display reserved characters or special characters.

Examples:
```html
&lt;       <!-- < -->
&gt;       <!-- > -->
&amp;      <!-- & -->
&nbsp;     <!-- Non-breaking space -->
&copy;     <!-- © -->
```

### 3. Lists in HTML
**Ordered list:**
```html
<ol>
  <li>HTML</li>
  <li>CSS</li>
</ol>
```

**Unordered list:**
```html
<ul>
  <li>React</li>
  <li>Node.js</li>
</ul>
```

**Description list:**
```html
<dl>
  <dt>HTML</dt>
  <dd>Markup language for web pages.</dd>
</dl>
```

### 4. Tables in HTML
Tables represent tabular data.
```html
<table>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Role</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Balram</td>
      <td>Developer</td>
    </tr>
  </tbody>
</table>
```
**Important elements:**
- `table`: Main table.
- `thead`: Header rows.
- `tbody`: Main data rows.
- `tfoot`: Footer rows.
- `tr`: Table row.
- `th`: Header cell.
- `td`: Data cell.

### 5. Meta Tags
Meta tags provide metadata about an HTML document.
```html
<meta charset="UTF-8">

<meta name="viewport"
      content="width=device-width, initial-scale=1.0">

<meta name="description"
      content="Learn web development.">
```
- `charset`: defines the character encoding.
- `viewport`: controls how mobile browsers size the page.
- `description`: a page summary often used by search engines.

**Important:** Do not add `user-scalable=no` or `maximum-scale=1` to the viewport tag. They block pinch-zoom, which hurts users with low vision and is an accessibility anti-pattern.

### 6. SEO and HTML
Important practices:
- Use a descriptive page title.
- Write a useful meta description.
- Use meaningful heading hierarchy.
- Use descriptive anchor text.
- Add appropriate alt text.
- Use semantic elements.
- Make pages accessible and crawlable.

**Important:** Semantic HTML supports SEO, but it does not guarantee higher rankings.

### 7. Accessibility Basics
Accessibility means making websites usable by people with different abilities and assistive technologies.

Important practices:
- Use semantic elements.
- Provide labels for inputs.
- Add meaningful alt text.
- Maintain keyboard navigation.
- Use visible focus indicators.
- Maintain sufficient color contrast.
- Use headings in a logical hierarchy.
- Use ARIA only when native HTML semantics are insufficient.

### 8. ARIA
ARIA stands for Accessible Rich Internet Applications.
It provides accessibility information for elements when native HTML does not provide enough semantic information.

Example:
```html
<button aria-label="Close menu">
  X
</button>
```
**Important rule:** Prefer native HTML elements before adding ARIA.

### 9. Data Attributes
Custom data attributes store additional information on HTML elements.
```html
<button data-product-id="101">
  Add to Cart
</button>
```
JavaScript can access them through:
```javascript
const button = document.querySelector("button");

console.log(button.dataset.productId);
```

### 10. Lazy Loading
Lazy loading delays loading certain resources until they are closer to being needed.

Example:
```html
<img
  src="product.jpg"
  alt="Product"
  loading="lazy">
```
Useful for below-the-fold images.
Do not blindly lazy-load the main above-the-fold or Largest Contentful Paint image, as this can delay loading of important content.

### 11. Favicon
A favicon is a small icon associated with a website, generally displayed in browser tabs.
```html
<link rel="icon" href="/favicon.ico">
```

### 12. HTML Document Structure
A standard HTML document:
```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">

  <meta name="viewport"
        content="width=device-width, initial-scale=1.0">

  <title>My Website</title>

  <meta name="description"
        content="My website description">
</head>

<body>
  <header>
    <h1>My Website</h1>

    <nav aria-label="Main navigation">
      <a href="/">Home</a>
      <a href="/about">About</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Welcome</h2>
      <p>Hello World!</p>
    </section>
  </main>

  <footer>
    <p>Copyright 2026</p>
  </footer>
</body>

</html>
```

---

## CATEGORY C – HTML CODING ROUND
For each exercise, understand the problem, write the markup yourself and then compare your solution.

### Task 1. Create a Semantic Webpage
**Problem:** Create a page with header, navigation, main content, sidebar and footer.

**Solution:**
```html
<header>
  <h1>My Website</h1>

  <nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
  </nav>
</header>

<main>
  <section>
    <h2>Latest Articles</h2>
    <article>
      <h3>HTML Fundamentals</h3>
      <p>Learn HTML basics.</p>
    </article>
  </section>

  <aside>
    <h2>Related Links</h2>
  </aside>
</main>

<footer>
  <p>Copyright 2026</p>
</footer>
```
**Concept tested:** Semantic HTML and document structure.

### Task 2. Create a Registration Form
```html
<form action="/register" method="POST">

  <label for="name">Full Name</label>
  <input type="text" id="name" name="name" required>

  <label for="email">Email</label>
  <input type="email" id="email" name="email" required>

  <label for="password">Password</label>
  <input type="password" id="password"
         name="password" minlength="8" required>

  <button type="submit">Register</button>

</form>
```
**Concept tested:** Forms, labels, input types and native validation.

### Task 3. Create a Login Form
```html
<form method="post">
  <label for="email">Email</label>
  <input type="email" id="email" name="email"
         autocomplete="email" required>

  <label for="password">Password</label>
  <input type="password" id="password" name="password"
         autocomplete="current-password" required>

  <button type="submit">Login</button>
</form>
```
**Concept tested:** Form controls and accessibility.

### Task 4. Create a Product Card
```html
<article>
  <img src="laptop.jpg" alt="Silver laptop"
       width="400" height="300">

  <h2>Laptop</h2>

  <p>Powerful laptop for developers.</p>

  <p>Price: ₹50,000</p>

  <button type="button" aria-label="Add to Cart: Laptop">
    Add to Cart
  </button>
</article>
```
**Concept tested:** Semantic content, images and buttons.

### Task 5. Create a Table
```html
<table>
  <thead>
    <tr>
      <th scope="col">Product</th>
      <th scope="col">Price</th>
      <th scope="col">Stock</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Laptop</td>
      <td>50000</td>
      <td>10</td>
    </tr>

    <tr>
      <td>Mouse</td>
      <td>500</td>
      <td>25</td>
    </tr>
  </tbody>
</table>
```
**Concept tested:** Tables and accessible headers.

### Task 6. Build a Blog Article Page
```html
<main>
  <article>
    <header>
      <h1>Understanding HTML</h1>
      <p>Published on 9 December 2026</p>
    </header>

    <section>
      <h2>Introduction</h2>
      <p>HTML structures web content.</p>
    </section>

    <section>
      <h2>Conclusion</h2>
      <p>HTML is essential for frontend development.</p>
    </section>
  </article>
</main>
```
**Concept tested:** Article, section and header.

### Task 7. Create an Accessible Navigation Menu
```html
<nav aria-label="Main">
  <ul>
    <li><a href="/" aria-current="page">Home</a></li>
    <li><a href="/services">Services</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```
`aria-current="page"` marks the link for the current page.  
**Concept tested:** Navigation landmarks, links and keyboard accessibility.

### Task 8. Create Responsive Images
```html
<picture>
  <source
    media="(max-width: 600px)"
    srcset="mobile-image.jpg">

  <img
    src="desktop-image.jpg"
    alt="Developer working on a laptop"
    width="1200" height="600">
</picture>
```
**Concept tested:** Responsive images and picture element.

### Task 9. Debug an Inaccessible Form
**Problem:**
```html
<input type="email" placeholder="Enter email">
<div onclick="submitForm()">Submit</div>
```

**Issues:**
1. Input has no associated label.
2. Div is being used as a button.
3. No explicit form structure.

**Improved solution:**
```html
<form>
  <label for="email">Email</label>

  <input
    type="email"
    id="email"
    name="email"
    required>

  <button type="submit">Submit</button>
</form>
```

### Task 10. Optimize Script Loading
**Problem:** Multiple scripts are blocking HTML parsing.

**Improved solution for dependent classic scripts:**
```html
<script defer src="vendor.js"></script>
<script defer src="app.js"></script>
```

**For independent scripts:**
```html
<script async src="analytics.js"></script>
```
**Concept tested:** Script loading, execution order and page performance.

---

## FINAL HTML INTERVIEW REVISION

### Most Important Differences to Memorize

| Comparison | Main difference |
| :--- | :--- |
| Tag vs Element | Markup vs complete element |
| HTML vs DOM | Markup document vs browser's document object model |
| div vs section | Generic container vs thematic grouping |
| section vs article | Thematic grouping vs self-contained content |
| strong vs b | Importance vs visual attention |
| em vs i | Stress emphasis vs alternate voice/mood |
| id vs name | Document identification vs form-data name |
| GET vs POST | Retrieve vs submit/change |
| disabled vs readonly | Not submitted vs submitted |
| radio vs checkbox | One choice vs multiple independent choices |
| absolute vs relative URL | Complete URL vs relative path |
| alt vs title | Alternative image text vs advisory information |
| async vs defer | Execute when ready vs execute after parsing in order |
| picture vs srcset | Art direction/source selection vs image candidates |

### Final Self-Assessment
Before moving to CSS, I should be able to:
1. Explain HTML fundamentals without reading notes.
2. Select correct semantic elements for a webpage.
3. Build accessible registration and login forms.
4. Explain GET vs POST and disabled vs readonly.
5. Explain async vs defer with execution order.
6. Explain DOM and how JavaScript interacts with it.
7. Build a semantic blog page and product card.
8. Create responsive image markup.
9. Identify accessibility problems in HTML.
10. Explain how HTML contributes to SEO and performance.

**Revision strategy:** Revise on the same day, next day, day 3, day 7 and day 15. Try to answer before looking at the notes.  
**Important:** Do not memorize every answer word-for-word. Understand the concept and explain it in your own words during the interview.

---

## OFFICIAL REFERENCE DOCUMENTATION
1. WHATWG HTML Living Standard – https://html.spec.whatwg.org/
2. MDN HTML Elements – https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements
3. MDN HTML Forms – https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms
4. MDN HTML Accessibility – https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML
5. MDN Script Element – https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script