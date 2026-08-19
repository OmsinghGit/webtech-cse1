
# HTML Basics

HTML (HyperText Markup Language) is used to **create and structure the content of webpages**.

---

## 1. Basic HTML Structure

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>

    <h1>Hello World</h1>
    <p>This is my webpage.</p>

</body>
</html>
```

### Important Tags

| Tag               | Purpose                 |
| ----------------- | ----------------------- |
| `<!DOCTYPE html>` | Defines HTML5 document  |
| `<html>`          | Root element            |
| `<head>`          | Contains metadata       |
| `<title>`         | Browser tab title       |
| `<body>`          | Visible webpage content |

---

# 2. Headings

HTML provides six levels of headings:

```html
<h1>Main Heading</h1>
<h2>Sub Heading</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

`<h1>` is the most important/largest heading, while `<h6>` is the least important.

---

# 3. Paragraph

```html
<p>This is a paragraph.</p>
```

`<p>` is used to define a paragraph.

---

# 4. Line Break

```html
Hello<br>
World
```

`<br>` moves the content to the next line.

It is a **void element**, so it doesn't need a closing tag.

---

# 5. Horizontal Line

```html
<hr>
```

`<hr>` creates a horizontal line or thematic break between sections.

It is also a **void element**.

---

# 6. Text Formatting Tags

```html
<b>Bold</b>
<strong>Important Text</strong>

<i>Italic</i>
<em>Emphasized Text</em>

<u>Underline</u>

<mark>Highlighted Text</mark>

<small>Small Text</small>

<del>Deleted Text</del>

<ins>Inserted Text</ins>

<sub>Subscript</sub>

<sup>Superscript</sup>
```

### Example

```html
<p>H<sub>2</sub>O</p>
<p>x<sup>2</sup></p>
```

---

# 7. `<div>` Tag

`<div>` is a **block-level container** used to group and organize HTML elements.

```html
<div>
    <h1>My Website</h1>
    <p>Welcome to my website.</p>
</div>
```

It is commonly used with **CSS and JavaScript**.

---

# 8. `<span>` Tag

`<span>` is an **inline container** used to style or manipulate a small part of content.

```html
<p>Hello <span>World</span></p>
```

### Difference

* `<div>` → Block-level container
* `<span>` → Inline container

---

# 9. Links / Anchor Tag

The `<a>` tag is used to create **hyperlinks**.

```html
<a href="https://www.google.com">Google</a>
```

### Open Link in New Tab

```html
<a href="https://www.google.com" target="_blank">
    Google
</a>
```

### Link to Another HTML Page

```html
<a href="about.html">About Us</a>
```

### Email Link

```html
<a href="mailto:example@gmail.com">Send Email</a>
```

### Phone Link

```html
<a href="tel:+911234567890">Call Us</a>
```

---

# 10. Images

The `<img>` tag is used to display images.

```html
<img src="image.jpg" alt="My Image">
```

### Important Attributes

| Attribute | Purpose             |
| --------- | ------------------- |
| `src`     | Image location/path |
| `alt`     | Alternative text    |
| `width`   | Image width         |
| `height`  | Image height        |

### Example

```html
<img
    src="images/profile.jpg"
    alt="Profile Picture"
    width="300"
    height="300"
>
```

`<img>` is a **void element**.

---

# 11. Image as a Link

You can make an image clickable by putting `<img>` inside `<a>`.

```html
<a href="https://www.google.com">
    <img src="google.png" alt="Google">
</a>
```

---

# 12. Lists

## Unordered List

Creates a bullet-point list.

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

## Ordered List

Creates a numbered list.

```html
<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

## Description List

```html
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>

    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
</dl>
```

---

# 13. Tables

Basic table structure:

```html
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>

    <tr>
        <td>Om</td>
        <td>21</td>
    </tr>
</table>
```

### Table Tags

| Tag       | Purpose       |
| --------- | ------------- |
| `<table>` | Creates table |
| `<tr>`    | Table row     |
| `<th>`    | Table header  |
| `<td>`    | Table data    |

---

# 14. Forms

Forms are used to collect user input.

```html
<form>
    <label>Name:</label>
    <input type="text">

    <label>Email:</label>
    <input type="email">

    <button type="submit">Submit</button>
</form>
```

### Common Form Tags

```html
<form>
<label>
<input>
<textarea>
<select>
<option>
<button>
```

---

# 15. Input Types

```html
<input type="text">

<input type="password">

<input type="email">

<input type="number">

<input type="date">

<input type="time">

<input type="file">

<input type="checkbox">

<input type="radio">

<input type="color">

<input type="range">

<input type="submit">

<input type="reset">
```

---

# 16. Label

`<label>` provides a name/description for an input.

```html
<label for="username">Username:</label>

<input
    type="text"
    id="username"
>
```

The `for` attribute should match the input's `id`.

---

# 17. Button

```html
<button>Click Me</button>
```

Common types:

```html
<button type="button">Click</button>
<button type="submit">Submit</button>
<button type="reset">Reset</button>
```

---

# 18. Textarea

Used for multi-line text input.

```html
<textarea
    rows="5"
    cols="30">
</textarea>
```

---

# 19. Select / Dropdown

```html
<select>
    <option>India</option>
    <option>USA</option>
    <option>UK</option>
</select>
```

---

# 20. Semantic HTML

Semantic tags clearly describe their purpose.

```html
<header>
<nav>
<main>
<section>
<article>
<aside>
<footer>
```

### Example

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <section>
        <h2>About Me</h2>
        <p>I am a CSE student.</p>
    </section>
</main>

<footer>
    Copyright 2026
</footer>
```

---

# 21. Audio

```html
<audio controls>
    <source src="song.mp3" type="audio/mpeg">
</audio>
```

`controls` provides play/pause and other controls.

---

# 22. Video

```html
<video controls width="500">
    <source src="video.mp4" type="video/mp4">
</video>
```

---

# 23. YouTube Video

YouTube videos are commonly embedded using `<iframe>`.

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    width="560"
    height="315">
</iframe>
```

---

# 24. iframe

`<iframe>` embeds another webpage or external content.

```html
<iframe
    src="https://example.com"
    width="500"
    height="300">
</iframe>
```

---

# 25. Comments

HTML comments are not displayed on the webpage.

```html
<!-- This is a comment -->
```

---

# 26. HTML Attributes

Attributes provide **additional information** about an HTML element.

```html
<a href="https://google.com" target="_blank">
    Google
</a>
```
 
Here:

* `href` → Attribute
* `target` → Attribute

### Common Attributes

```text
id
class
href
src
alt
title
style
width
height
target
name
value
placeholder
required
disabled
```

---

# 27. `id` Attribute

Used to uniquely identify an element.

```html
<p id="intro">Hello World</p>
```

An `id` should generally be unique within a page.

---

# 28. `class` Attribute

Used to group elements, especially for CSS and JavaScript.

```html
<p class="text">Hello</p>
<p class="text">Welcome</p>
```

Multiple elements can have the same class.

---

# 29. `title` Attribute

Provides additional information, often displayed as a tooltip.

```html
<p title="This is additional information">
    Hover over me
</p>
```

---

# 30. HTML Entities

Special characters can be represented using HTML entities.

```html
&lt;    <
&gt;    >
&amp;   &
&nbsp;  space
&quot;  "
&copy;  ©
```

Example:

```html
<p>5 &lt; 10</p>
```

---

# 31. Metadata

Metadata means **data about data**.

It provides information about the webpage to browsers and search engines.

```html
<head>
    <meta charset="UTF-8">

    <meta
        name="description"
        content="My personal portfolio"
    >

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <title>My Portfolio</title>
</head>
```

---

# 32. Linking CSS

External CSS can be connected using `<link>`.

```html
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

---

# 33. JavaScript

JavaScript can be added using `<script>`.

```html
<script src="script.js"></script>
```

---

# 34. Common HTML Tags – Quick Revision

| Tag        | Use                       |
| ---------- | ------------------------- |
| `html`     | Root element              |
| `head`     | Metadata                  |
| `title`    | Browser tab title         |
| `body`     | Visible content           |
| `h1-h6`    | Headings                  |
| `p`        | Paragraph                 |
| `br`       | Line break                |
| `hr`       | Horizontal/thematic break |
| `div`      | Block container           |
| `span`     | Inline container          |
| `a`        | Link                      |
| `img`      | Image                     |
| `ul`       | Unordered `list`          -|
| `ol`       | Ordered list              |
| `li`       | List item                 |
| `table`    | Table                     |
| `tr`       | Table row                 |
| `th`       | Table header              |
| `td`       | Table data                |
| `form`     | Form                      |
| `input`    | Input field               |
| `label`    | Input label               |
| `textarea` | Multi-line input          |
| `select`   | Dropdown                  |
| `option`   | Dropdown option           |
| `button`   | Button                    |
| `header`   | Header                    |
| `nav`      | Navigation                |
| `main`     | Main content              |
| `section`  | Section                   |
| `article`  | Independent content       |
| `aside`    | Side content              |
| `footer`   | Footer                    |
| `audio`    | Audio                     |
| `video`    | Video                     |
| `iframe`   | Embedded content          |
| `link`     | External resource         |
| `script`   | JavaScript                |

---

# 35. Void Elements

Void elements **do not have closing tags**.

Common examples:

```html
<br>
<hr>
<img>
<input>
<meta>
<link>
```

Correct:

```html
<img src="image.jpg" alt="Image">
```

Incorrect:

```html
<img></img>
```

---

# 36. Block vs Inline Elements

### Block Elements

Usually start on a new line and take the available width.

Examples:

```html
<div>
<p>
<h1>
<section>
<header>
<footer>
```

### Inline Elements

Usually stay within the same line.

Examples:

```html
<span>
<a>
<strong>
<em>
<img>
```

---

# 37. Important HTML Concepts

### Hypertext

Text containing links that allow navigation between webpages/documents.

### Markup

Using tags to **define/identify the structure and meaning of content**.

### Element

Usually consists of:

```text
Opening Tag + Content + Closing Tag
```

Example:

```html
<p>Hello</p>
```

### Attribute

Provides additional information about an element.

```html
<a href="https://google.com">
```

`href` is an attribute.

---

# 38. Mini HTML Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <title>My Portfolio</title>
</head>

<body>

    <header>
        <h1>Om Singh</h1>
        <p>Computer Science Student</p>
    </header>

    <hr>

    <main>

        <section>
            <h2>About Me</h2>
            <p>
                I am learning Software Engineering,
                AI and Full-Stack Development.
            </p>
        </section>

        <section>
            <h2>My Skills</h2>

            <ul>
                <li>C++</li>
                <li>HTML</li>
                <li>CSS</li>
                <li>JavaScript</li>
            </ul>
        </section>

        <section>
            <h2>My Profile</h2>

            <img
                src="profile.jpg"
                alt="Profile Picture"
                width="200"
            >

            <br><br>

            <a
                href="https://github.com"
                target="_blank"
            >
                Visit GitHub
            </a>
        </section>

    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>

</html>
```

---

# HTML Learning Order

For learning HTML properly, follow this order:

1. Basic HTML structure
2. Headings & paragraphs
3. Text formatting
4. Links
5. Images
6. Lists
7. Tables
8. Forms & inputs
9. `div` & `span`
10. Attributes
11. Semantic HTML
12. Audio & video
13. iframe
14. Metadata
15. HTML + CSS
16. HTML + JavaScript

> **Important:** HTML has many more specialized tags, but these are the **core tags you should know before moving to CSS and JavaScript**.


<ul> → Unordered List → Bullets
<ol> → Ordered List   → Numbers
<dl> → Description List
<li> → List Item
<dt> → Description Term
<dd> → Description Details