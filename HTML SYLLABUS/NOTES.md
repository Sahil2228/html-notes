# Web Technology & HTML Basics

---

## 1. Web Technology
* In web technology, we create a web application that can be accessed using a browser through an internet connection.
* To develop a web application, we need three core technologies:
  1. **HTML:** Used to display the content and structure on the webpage.
  2. **CSS:** Used to style the webpage.
  3. **JavaScript:** Used to add functionality and logic into the webpage (since a markup language like HTML can only display content).

### Website vs. Webpage
* **Website:** A collection of $N^{\text{th}}$ number of webpages.
* **Webpage:** A single document or file written in HTML.
  * *Example:* Amazon is a website containing multiple webpages like About Us, Login Page, etc.

### Rendering Engine
* A **Rendering Engine** is a browser component present in each and every browser, responsible for reading or interpreting HTML and CSS code on the browser side.

```text
Browser ──▶ Rendering Engine (Reading / Interpreting CSS or HTML)
```

---

## 2. Applications
An **Application** is a set of instructions used for performing specific operations or tasks. The functionality of each application is different.

### Three Types of Applications
1. **Desktop Application**
   * Installed directly on a laptop/desktop and can be accessed **without an internet connection**.
   * *Example:* VLC Media Player.
2. **Web Application**
   * Accessed using a **browser** with the help of the internet.
   * For transferring data, an internet connection is **mandatory**.
   * *Examples:* WhatsApp Web, Instagram Web.
3. **Mobile Application**
   * Installed on mobile phones and tablets.
   * Can be accessed with or without an internet connection, though an internet connection is **mandatory** for transferring data.
   * *Examples:* WhatsApp, Instagram apps.

### Types of Web Applications

| Feature | 1. Static Application | 2. Dynamic Application |
| :--- | :--- | :--- |
| **Content / Data** | Remains the same for all users | Different for every user |
| **Database** | Not mandatory | Mandatory |
| **User Interaction** | Less | More |
| **Examples** | TutorialsPoint, W3Schools | Instagram feed, LinkedIn posts, YouTube Shorts |

---

## 3. How the Web Works

```text
┌─────────────────────────┐       DNS Protocol / Request        ┌─────────────────────────┐       ┌─────────────────────────┐
│         Browser         │ ──────────────────────────────────▶ │         Server          │ ────▶ │    Global Repository    │
│ (https://amazon.com)    │                                     │                         │       │ (Stores .html, .css,    │
│ Can put URL/Domain Name │ ◀────────────────────────────────── │ Processes request       │       │  .js files e.g. amazon) │
└─────────────────────────┘              Response               │ (Can read IP Address)   │       └─────────────────────────┘
                                             │                  └─────────────────────────┘
                                     ┌───────┴───────┐
                                     ▼               ▼
                              +ve Response     -ve Response
                                   │                 │
                                   ▼                 ▼
                                Website       Warning Message
                                          ("This site can't be reached")
```

### Explanation
1. When sending a request with the help of a browser through a **URL** or **Domain Name**, the request goes to the **Server**. The server processes the request and checks inside the **Global Repository** whether the particular website file is present or not.
2. Based on that, the server sends back a response of two types:
   * **I) `+ve` response**
   * **II) `-ve` response**
3. If it is a **`+ve` response**, we get the particular website file. If it is a **`-ve` response**, we get a warning message (i.e., *"This site can't be reached"*).
4. While sending a request, the browser uses the **DNS Protocol (Domain Naming System)** to convert the **Domain Name** into an **IP Address**, because the server can only understand IP addresses, not domain names.

---

## 4. Types of Layers (Web Architecture)

1. **Presentation Layer (Frontend)**
   * Visible to the user, and the user can directly interact with this layer.
   * **Technologies used:** HTML, CSS, JS, TypeScript, and libraries/frameworks like Angular and React.
2. **Business or Logic Layer (Middleware)**
   * Responsible for writing web application logic.
   * Connects the **Presentation Layer** with the **Data Storage Layer**.
   * **Languages used:** Java, Python, PHP, JavaScript (JS), etc.
3. **Data Storage / Persistence Layer (Backend)**
   * Used for storing data into a database (either Non-Relational or RDBMS).
   * **Non-Relational Databases:** MongoDB, Compass, DynamoDB.
   * **RDBMS (Relational Databases):** MySQL, SQL, MSSQL, etc.

### Current Versions
* **HTML:** `HTML5`
* **CSS:** `CSS3`
* **JavaScript:** `JS (ES25)` *(Browser Support: `ES6`)*

---

## 5. HTML Introduction
* **HTML** stands for **HyperText Markup Language** and is used for displaying content and creating the structure of a webpage.
* The current version of HTML is **HTML5**.
* To create an HTML document, use the file extension **`.html`** or **`.htm`**.
* **VS Code Shortcuts:**
  * `cmd` opens the Command Prompt, and `code .` opens the current folder in VS Code.
  * Typing `!` or `html:5` generates the predefined starter code, known as **Boilerplate code**.

### Structure of HTML Code (Boilerplate Code)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
</head>
<body>
    <!-- Webpage content goes here -->
</body>
</html>
```

```html
<!DOCTYPE html> // shows the document type is html and the current version is html 5.
<html lang="en"> // html is the parent of the head and the body tag and the lang specifies the language of the webpage and it takes subject code has value, by default it is english.
<head> // this tag is used for showing information regarding the webpage.it has various tags like meta, title and style tags.
    <meta charset="UTF-8"> // meta tag is used for passing the meta data regarding the webpage. and charset defines which character set we can use. and UTF-8 tell that we can use any characters like numbers, alphabets, digits, emojis, special character.
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> // used for making the webpage responsive.webpage will become dynamic with the device size.also defines the zoom level for the webpage.
    <title>Boiler Plate code.</title> //title for the document or webpage.
</head>
<body>  //all the main thing that we need to display on our webpage should be mention inside this and this is the main element for all the html elements.
    
</body>
</html>
```
1. **`<!DOCTYPE html>`**
   * Specifies the document type (`html`) along with the current version (`HTML5`).
2. **`<html lang="en">`**
   * The root (parent) element for `<head>` and `<body>`.
   * Takes the `lang` attribute, which specifies the language of the webpage using a language code (default value is `en` for English).
3. **`<head>`**
   * Passes metadata and configuration related to the webpage; contains tags like `<meta>`, `<title>`, `<style>`, etc.
4. **`<meta charset="UTF-8" />`**
   * `<meta>` passes metadata about the webpage.
   * The `charset` attribute specifies the character set (`UTF-8`), allowing alphabets, digits, emojis, and special characters.
5. **`<meta name="viewport" content="width=device-width, initial-scale=1.0">`**
   * Makes the webpage **responsive** so it arranges properly based on device screen size and sets the initial zoom level.
6. **`<title></title>`**
   * Provides the title for the HTML document (shown in the browser tab).
7. **`<body></body>`**
   * Anything we want to display on the website must be placed inside the `<body>` tag; it is the main container for all visible HTML elements.

---

## 6. Basic HTML Tags

### 1) Heading Tags (`<h1>` to `<h6>`)
* Used for displaying headings over the webpage.
* Has **six variants** starting from `<h1>` to `<h6>`.
* The difference between each heading tag is font size: `<h1>` is the largest and `<h6>` is the smallest.
* **Display Type:** **Block-level element** (takes the full width of the browser, and accepts `height` and `width` properties).
* **Default Font Sizes:**
  * `h1` = `2em`
  * `h2` = `1.5em`
  * `h3` = `1.17em`
  * `h4` = `1em`
  * `h5` = `0.83em`
  * `h6` = `0.67em`
* **Emmet Shortcut:** `h${heading $}*6`

### 2) Image Tag (`<img />`)
* Used for displaying an image on the webpage.
* Takes two primary attributes:
  * **`src` (Source):** Takes a downloaded image path or a copied image link address as its value.
  * **`alt` (Alternative Text):** Displays fallback text if the image path is incorrect or fails to load.
* **Display Type:** **Inline-block element** (takes only content width by default, but allows `height` and `width` properties).

### 3) Paragraph Tag (`<p></p>`)
* Used for displaying paragraphs on the webpage; collapses extra spaces and line breaks.
* **Display Type:** **Block-level element**.
* **Emmet Shortcut:** Use `lorem` to generate random placeholder text (e.g., `lorem3` for 3 words).

### 4) Preformatted Tag (`<pre></pre>`)
* Similar to the paragraph tag, **except it preserves line breaks and spaces** exactly as written in the code.
* **Display Type:** **Block-level element**.
* **Emmet Examples:**
  * `lorem<number>` $\rightarrow$ generates that number of words (e.g., `lorem3`).
  * `lorem*<number>` $\rightarrow$ generates that number of lines (e.g., `lorem*3`).

### 5) Span Tag (`<span></span>`)
* Used to highlight or style a specific word or section inside a paragraph.
* **Display Type:** **Inline-level element** (takes only content width, and `height` and `width` properties have no effect on its size).

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Basic HTML Tags.</title>
    <link rel="stylesheet" href="BasicHtmlTags.css">
</head>
<body>
    <h1>1.Heading Tag.</h1>
    <ol>
        <li>Heading tag is used for displaying Headings over the webpage.</li>
        <li>It has 6 variants starting from h1 to h6 various in size.</li>
        <li>It is a Block level Element, means it ocuupy the whole width of the browser.But we can use height and width property.</li>list
        <li>size of heading tags are: <ol>
            <li><h1 class="heading">Heading 1 = 2 em.</h1></li>
            <li><h2 class="normal">Heading 2 = 1.5 em.</h2></li>
            <li><h3>Heading 3 = 1.17 em.</h3></li>
            <li><h4>Heading 4 = 1 em.</h4></li>
            <li><h5>Heading 5 = 0.83 em.</h5></li>
            <li><h6>Heading 6 = 0.67 em.</h6></li>
        </ol></li>
        <li>Its Shortcut is: h${heading$}*6</li>
    </ol>
    <hr>
    <hr>
    <h1>2.img Tag</h1>
    <ol>
        <li>It is used for displaying the images in the webpage.It has 2 attributes src and alt.</li>
        <li>src is used for the source of the image.</li>
        <li>alt is alternate image name shown when the image path is incorrect.</li>
        <li>img tag is a Inline Block Level Element tag. It takes Content Width, but we can use height and width property. </li>
        <li>Syntax: <(img src=" " alt=" "/)></li>
        <span>Example:</span>
        <br>
        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRsubI1xnS2EsbFC7IKOtHXy3o2yp5zNGHX8-mLk-0nVw&s" alt="HTML Symbol.">
    </ol>
    <hr><hr>
    <h1>3.p tag.</h1>
    <ol>
        <li><p>It is used for displaying paragraph on the webpage.</p></li>
        <li>It will Not take line break and spaces. Example:- <br> <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ex dolorem esse incidunt                                                                                                               
            
            
            
            quia consequatur debitis accusantium, laboriosam eum tempore est aliquam totam tenetur voluptates hic velit soluta delectus quidem vero?</p></li>
        <li>It is a Block Level Element.</li>
    </ol>
    <hr><hr>

    <h1>4.pre Tag.</h1>
    <ol>
        <li>similar to p tag but it will take line-break and spaces.</li>
        <li>It is a Block Level Element</li>
        <li>Example: <br> <pre>Lorem                   ipsum dolor,                           
            
            
            sit amet consectetur adipisicing elit. Deleniti, consequuntur.
        </pre></li>
    </ol>
    <hr><hr>

    <h1>5.span Tag.</h1>
    <ol>
        <li>Used to highlight words in the paragraph.</li>
        <li>Inline Level Element.It will take content width and we cannot use the height and weight property.</li>
        <li>Even when we use the height and width tag the size of span tag will not affect.</li>
        <li>Example:- <br><span class="span-check">I am a Span Example.</span></li>
        <li>Example:- <p>Lorem ipsum dolor <span>sit amet</span> consectetur adipisicing.</p></li>
    </ol>
</body>
</html>
```

```css
.heading{
    width: 400px;
    height: 100px;
    background-color: aqua;
}

.normal{
    background-color: aquamarine;
}

.span-check{
    width: 400px;
    height: 100px;
    background-color:burlywood
}
```
---

## 7. Elements & Display Types
An **Element** is a combination of an **opening tag** and a **closing tag** along with content or children.

### Three Types of Elements
1. **Block-Level Element**
   * Takes the whole width of the browser, and we can provide `height` and `width` properties.
   * *Examples:* Heading tags (`<h1>`–`<h6>`), `<p>`, `<pre>`.
2. **Inline-Block Element**
   * Takes only content width, and we can provide `height` and `width` properties.
   * *Example:* `<img />`.
3. **Inline-Level Element**
   * Takes only content width, and we **cannot** provide `height` and `width` properties.
   * *Example:* `<span>`.

---

## 8. Formatting Tags

| Tag(s) | Purpose / Output | Notes |
| :--- | :--- | :--- |
| `<b>` or `<strong>` | Makes text appear **Bold** | `<strong>` adds semantic importance |
| `<u>` or `<ins>` | Adds an **Underline** to the text | `<ins>` represents inserted text |
| `<i>` or `<em>` | Makes text appear *Italic* | `<em>` adds semantic emphasis |
| `<del>` or `<strike>` | Adds a strikethrough line over text | `<strike>` is deprecated; use `<del>` nowadays |
| `<q>` | Adds double quotes `" "` around the element | Used for short inline quotations |
| `<sup>` | **Superscript** | Displays text slightly above the baseline (e.g., $x^2$) |
| `<sub>` | **Subscript** | Displays content slightly below the baseline (e.g., $H_2O$) |

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formating Tags</title>
</head>
<body>
    <h1>Formating Tags</h1>
    <ol>

        <li>b tag or Strong Tags:- It is used for making the text bold.Example:- My name is <b>Sahil Rajesh Phalke</b> and i am a <strong>Developer.</strong></li>
        <li>u or ins tag:- It is used for making underline to any text.Example. My Name is <u>Sahil Rajesh Phalke</u> and I am a <ins>Developer.</ins></li>
        <li>i and em Tags:-These tags are used for styling purpose, it makes the text italic.Example:- My Name is <i>Sahil Rajesh Phalke</i> and i am a <em>Developer.</em></li>
        <li>del and Strike Tags:- It is used for providing lines over the html element.Strike is depricated we use del nowadays.Example:- My name is <del>Sahil Rajesh Phalke</del> and I am a <strike>Developer.</strike></li>
        <li>q tags:- It is used for giving double qoutes to the text. Example:- My name is <q>Sahil Rajesh Phalke</q> and I am a <q>Developer.</q></li>
        <li>sup tag:- It stands for SuperScript and is used for showing elements above the text. Example. My Name is Sahil Rajesh Phalke <sup>Champion</sup>and I am a Developer <sup>Brilliant</sup></li>
        <li>Sub tag:- It stands for SubScript and it is used for writing text below the text. Example:- My Name is Sahil Rajesh Phalke <sub>Champion</sub> and I am a Developer <sub>Brilliant.</sub></li>
    </ol>
</body>
</html>
```
---
## 9. Void Elements
* **Void elements** are self-closing tags that do not have closing tags or inner content; they are used to add specific functionality or structure to an HTML document:
  1. **`<br />`:** Provides a line break.
  2. **`<hr />`:** Displays a horizontal line across the webpage.
  3. **`<input>`:** Displays an input field on the webpage for taking values from users.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Void Elements</title>
    <link rel="stylesheet" href="./VoidElements.css">
</head>
<body>
    <h1>Void Elements</h1>
    <p>Void Elements:-they are used for addiing some functionality to the html elements.</p>
    <ol>
        <li>br tag:- It is used for providing line breaks.Example:- My Name is Sahil Rajesh Phalke. <br> I am a Developer.</li>
        <li>hr tag:- It is used for displaying a horizontal line. Example:- My Name is Sahil Rajesh Phalke. <hr> I am a Developer.</li>
        <li>input tag:- It displays an input field and is used to take input from the users. Example:- My Name is <input type="text"></li>
    </ol>
    <hr><hr>
    <h1>Div Tag</h1>
    <ol>
        <li>It is a Parent for any html elements and It is container which is used for storing the html elements.</li>
        <li>It is a Block Level Element.</li>
        <li>Example:- 
            <div>
                <h1>This is a Heading Tags inside a Div Tag.</h1>
                <p>This is a Paragraph Tag inside a Div Tag.</p>
                <pre>This is a Pre Tag inside a Div Tag.</pre>
            </div>
        </li>
    </ol>
</body>
</html>
```

# HTML Container, Attributes, Links, Lists, Tables, Marquee, Multimedia & Forms

---

## 1. `<div>` Tag (Container Element)
* `<div>` is a **parent element** and container used for grouping and storing other HTML elements.
* It is a **Block-level element**, and inside a `<div>` tag we can pass text or child elements (tags).

---

## 2. Attributes
* **Attributes** are used to provide additional or extra information for an HTML element.
* They must always be present in the **opening tag**.
* **Syntax:**
  ```html
  <tag attribute-name="value">Content</tag>
  <!-- Example: src="image path" -->

  <!-- Boolean attributes (without a value): -->
  <tag required>
  <tag reversed>
  <tag controls>
  ```

### Types of Attributes

```text
                       Types of Attribute
                               │
              ┌────────────────┴────────────────┐
              ▼                                 ▼
       Core Attributes            Element-Specific Attributes
     (id, class, title, style)         (src, alt, href, etc.)
```

#### 1) Core Attributes
Core attributes can be passed to **every** HTML element and include four types: `id`, `class`, `style`, and `title`.

1. **`id`:**
   * Used for targeting a **single element**.
   * It must be **unique** and can contain only a **single value**.
   * Targeted in CSS using `#` (hash).
2. **`class`:**
   * Used for targeting **one or multiple elements**.
   * It takes multiple values (a collection of space-separated values).
   * Targeted in CSS using `.` (dot).
3. **`title`:**
   * Displays a **pop-up tooltip box** containing a message when the user hovers the cursor over the HTML element.
4. **`style`:**
   * Used for providing **Inline CSS** (which has higher priority compared to Internal or External CSS).
   * Accepts `property: css-value;` pairs (e.g., `style="color: blue;"`).

#### 2) Element-Specific Attributes
* Designed only for specific HTML elements and cannot be used on every tag.
* *Examples:* `src` and `alt` can only be used on tags like `<img>`, and `href` is used on `<a>`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Attributes</title>
    <link rel="stylesheet" href="./Attributes.css">
</head>
<body>
    <h1>Attributes</h1>
    <p>Attributes are used for giving additional or extra info about the html element. It must be mentioned in the Opening Tag.</p>
    <h2>Types of Attributes.</h2>
    <ol>
        <li>Core Attributes.</li>
        <li>Elements Specific Attributes.</li>
    </ol>

    <ol>
        <p>Core Attributes:</p>
        <li id="id-tag">id:- It is used for selecting a single Elements and it should be unique.It has only Single Value. # is used for targeting the id tag. </li>
        <li class="class-tag one-more">class:- It is used for selecting one or multiple elements.It takes multiple values or collection of values. .(dot) is used for targeting the class tag.</li>
        <li title="title tag" >title:- It is used for displaying a pop-up box when the cursor is over that html element.</title></li>
        <li>Style:- It is used for providing inline css and it has more priority compared to internal or external css.Example:- My name is <span style="background-color: aqua;">Sahil Rajesh Phalke</span></li>
    </ol>
    <ol>
        <p>Elements Specific Attributes: designed only for specific attributes cannot be used with any html attributes.</p>
        <li>src:- used in img tag.</li>
        <li>alt:- used in img tag.</li>
        <li>href</li>
    </ol>

</body>
</html>
```

```css
#id-tag{
    background-color: blue;
}

.one-more{
    background-color: aqua;
}
.class-tag{
    font-size: large;
    font-style: italic;
    font-weight: bolder;
}
```
---

## 3. Anchor Tag (`<a href=""></a>`)
* Used for creating **hyperlinks** to navigate from one page to another.
* It is an **Inline-level element**.
* Using an anchor tag, you can convert text, paragraphs, or images into clickable links.
* **Key Attributes:**
  * **`href`:** Accepts a URL or a local file path as its value.
  * **`target="_blank"`:** Opens the linked page in a **new browser tab**.

### Three States of an Anchor Tag
1. **Unvisited State:** When the user has not clicked on the link yet; default color is **Blue**.
2. **Visited State:** When the user has clicked on the link at least once; default color is **Purple**.
3. **Active State:** At the exact moment the user is clicking on the link; default color is **Red**.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anchor Tag</title>
</head>
<body>
    <h1>Anchor Tag.</h1>
    <ol>
        <li>It is used for creating hyperlinks and with the help of this tag we can navigate from one page to other.</li>
        <li>Anchor tag is a Inline Level Element.</li>
        <li>we can convert image to link, paragraph to link. Example:- <a href="ImgExample.html">example1</a> and <a href="ParaExample.html"> this is an example of para to link</a></li>
        <li>it has one attribute "href" which takes url or file path as a value.</li>
        <li>Taget=_blank is used for creating anew tab along with redirecting a new page. Example:- <a href="NewTab.html" target="_blank">New Tab</a></li>
    </ol>
    <ol>
        <p>Anchor tag has 3 States:-</p>
        <li>Unvisited State:-when the user not clicked color blue.</li>
        <li>Visited State:- when the user has clicked atleast one single times then color purple.</li>
        <li>Active State:- when the user is clicking on the link and color is red.</li>
    </ol>
</body>
</html>
```
---

## 4. Lists in HTML
There are **four types of lists** in HTML:

### 1) Ordered List (`<ol>`)
* Follows a specific order or sequence.
* Uses `<ol>` to create the ordered list and `<li>` for each list item.
* By default, it uses numbers (`1, 2, 3...`).
* **Attributes of `<ol>`:**
  * **`type`:** Changes the numbering style and accepts 5 values:
    1. `1` (Default numbers: `1, 2, 3...`)
    2. `A` (Uppercase letters: `A, B, C...`)
    3. `a` (Lowercase letters: `a, b, c...`)
    4. `I` (Uppercase Roman numerals: `I, II, III...`)
    5. `i` (Lowercase Roman numerals: `i, ii, iii...`)
  * **`start`:** Defines the starting number of the list (takes a numeric value, e.g., `start="5"`).
  * **`reversed`:** Reverses the numbering order (e.g., `3, 2, 1`) while keeping the content in the same order.

### 2) Unordered List (`<ul>`)
* Does not follow any sequence; uses bullet points instead.
* Uses `<ul>` to create the unordered list and `<li>` for each list item.
* **Attributes of `<ul>`:**
  * **`type`:** Accepts 4 values (default is `disc`; if an invalid value is passed, it falls back to `disc`):
    1. `disc` (filled circle — default)
    2. `circle` (hollow circle)
    3. `square` (filled square)
    4. `none` (no bullet)

### 3) Description List (`<dl>`)
* Used for creating a list of terms along with their descriptions or definitions:
  * **`<dl>`:** Creates the description list container.
  * **`<dt>`:** Creates the **Description Term**.
  * **`<dd>`:** Creates the **Description Data** (definition).

### 4) Nested List
* Creating a list inside another list is called a **Nested List**.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>List</title>
</head>
<body>
    <h1>List</h1>
    <p>Lists are of 4 types.</p>
    <ol>
        <li>Ordered List: <br>
            <ol>
                <li>It follows a sequence.</li>
                <li>deafult list type = Number.</li>
                <li>Type attributes is used of changing the type of the list and it takes 5 values.
                    <ol>
                        <li>Type = "1"(default). <br>
                            Example:- <ol type="1">
                                <li>apple</li>
                                <li>banana</li>
                                <li>mango</li>
                                <li>orange</li>
                            </ol>
                        </li>
                        <br>
                        <li>Type = "A" <br>
                            Example:- <ol type="A">
                                <li>apple</li>
                                <li>banana</li>
                                <li>mango</li>
                                <li>orange</li>
                            </ol></li>
                            <br>
                        <li>Type = "a" <br>
                            Example:- <ol type="a">
                                <li>apple</li>
                                <li>banana</li>
                                <li>mango</li>
                                <li>orange</li>
                            </ol></li>
                            <br>
                        <li>Type = "I" <br>
                            Example:- <ol type="I">
                                <li>apple</li>
                                <li>banana</li>
                                <li>mango</li>
                                <li>orange</li>
                            </ol></li>
                            <br>
                        <li>Type = "i" <br>
                            Example:- <ol type="i">
                                <li>apple</li>
                                <li>banana</li>
                                <li>mango</li>
                                <li>orange</li>
                            </ol></li>
                    </ol>
                </li>
                <br>
                <li>Start attribute decides from where the list should start and it takes number as a value.</li>
                <li>reversed attribute is used to reverse the order but the content stays the same.</li>
            </ol>
        </li>
        <br><br>
        <li>Unordered List: <br>
        <ol>
            <li>It does not follows any sequence.</li>
            <li>Default list type is Disc.</li>
            <li>Types of attributes are four: <br>
            <ol>
                <li>Disc <br>
                <ul type="disc">
                    <li>apple</li>
                    <li>banana</li>
                    <li>mango</li>
                    <li>orange</li>
                </ul></li>
                <li>circle <br>
                <ul type="circle">
                    <li>apple</li>
                    <li>banana</li>
                    <li>mango</li>
                    <li>orange</li>
                </ul></li>
                <li>Sqaure <br>
                <ul type="square">
                    <li>apple</li>
                    <li>banana</li>
                    <li>mango</li>
                    <li>orange</li>
                </ul></li>
                <li>None <br>
                <ul type="none">
                    <li>apple</li>
                    <li>banana</li>
                    <li>mango</li>
                    <li>orange</li>
                </ul></li>
            </ol></li>
            <li>If we pass any other value then the predefined values then default disc will be applicable.</li>
        </ol></li>
        <br><br>
        <li>Description List: It is used for creating a list along with description or definition. Example:- <br><br>
        <dl>
            <dt>HTML</dt>
            <dd>The standard markup language for creating web pages.</dd>

            <dt>CSS</dt>
            <dd>A style sheet language used for describing the presentation of a document.</dd>
        </dl>
</li>
        <br><br>
        <li>Nested List: It is used for creating list inside another list.</li>
    </ol>
</body>
</html>
```

---

## 5. Table Tag (`<table></table>`)
Used for storing and displaying values in a structured tabular format.

### Core Table Tags
* **`<table></table>`:** Creates the table container.
* **`<tr></tr>`:** Creates a **Table Row**.
* **`<th></th>`:** Creates a **Table Heading** cell (bold and centered by default).
* **`<td></td>`:** Creates **Table Data** (standard cells).
* **`<thead></thead>`:** Separates the header section of the table.
* **`<tbody></tbody>`:** Separates the body (data) section of the table.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tables</title>
    <link rel="stylesheet" href="./Tables.css">
</head>
<body>
    <h1>Tables</h1>
    <ol>
        <li>It is used for storing the values in a structured format.</li>
        <li>Table tag is used for creating the table.</li>
        <li>tr tag is used for creating table row.</li>
        <li>th tag is used for  creating the table head.</li>
        <li>td tag is used for creating the table data.</li>
        <li>thead tag is used for seperating the table heading.It is like semantic tag that tells where the head tag should be.</li>
        <li>tbody tag is used for seperating the body section.It is like semantic tag that tells where the body or data elements should be.</li>
    </ol>
    <h2>Example:-</h2>
    <table > <!--border="1" is depricating in html5 all the styling should be given in the style tag or css file.-->
        <thead>
            <tr>
                <th>Name</th>
                <th>Subject</th>
                <th>Rollno.</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Sahil</td>
                <td>Sanskrit</td>
                <td>1</td>
            </tr>
            <tr>
                <td>Aradhana</td>
                <td>Sanskrit</td>
                <td>2</td>
            </tr>
            <tr>
                <td>Apeksha</td>
                <td>Maths</td>
                <td>3</td>
            </tr>
        </tbody> 
    </table>
</body>
</html>
```

### Attributes & Styling of `<table>`
1. **`border`:** Provides a border around the table and accepts thickness as a value (e.g., `border="1"`).
2. **`border-collapse: collapse`:** CSS property used to merge double borders into a single clean border (e.g., `style="border-collapse: collapse;"`).
3. **`cellpadding`:** Provides space **between the content and the cell border** (inside the cell).
4. **`cellspacing`:** Provides space **between adjacent cells**.

```css
  table {
    border-collapse: collapse; /* Removes gaps between borders */
    border-spacing: 0;         /* Replaces cellspacing */
    width: 100%;
  }

  table, th, td {
    border: 1px solid black;   /* Replaces border="1" */
  }

  th, td {
    padding: 10px;             /* Replaces cellpadding="10" */
    text-align: left;
    text-align: center;
  }
```
### Attributes of `<td>` (and `<th>`)
1. **`rowspan`:** Merges multiple rows vertically; pass the number of rows to merge as its value (e.g., `rowspan="2"`).
2. **`colspan`:** Merges multiple columns horizontally; pass the number of columns to merge as its value (e.g., `colspan="2"`).

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Attributes of Table Tag.</title>
    <!-- <link rel="stylesheet" href="Tables.css"> -->
</head>
<body>
    <h1>Attributes of Table Tags.</h1>
    <ol>
        <li>border:- It is used for providing the border of the table and thickness as a value.It is depricated in html5 all the styling should be mentioned in the css or style tag.</li>
        <li>border-collapse:collapse :- used to merge all the double borders.</li>
        <li>Cellpadding:- It is used for providing space between the content and the border i.e within the cell. In Css padding attribute is used in place of cellpadding.</li>
        <li>CellSpacing:- It is used for providing spaces betweeen the cells.In Css border-spacing is used in place of cellspacing.</li>
    </ol>
    <br><br>
    <table style="border: 1px solid black;"> <!--border="1" is depricating in html5 all the styling should be given in the style tag or css file.-->
        <thead>
            <tr  >
                <th style="border: 1px solid black;">Name</th>
                <th>Subject</th>
                <th>Rollno.</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Sahil</td>
                <td>Sanskrit</td>
                <td>1</td>
            </tr>
            <tr>
                <td>Aradhana</td>
                <td>Sanskrit</td>
                <td>2</td>
            </tr>
            <tr>
                <td>Apeksha</td>
                <td>Maths</td>
                <td>3</td>
            </tr>
        </tbody> 
    </table>

    <h2>Example:-</h2>

<table style="width: 100%; border-collapse: collapse; table-layout: fixed; border: 1px solid black;">
  <thead>
    <tr>
      <th style="border: 1px solid black; padding: 14px; text-align: center;">Name</th>
      <th style="border: 1px solid black; padding: 14px; text-align: center;">Subject</th>
      <th style="border: 1px solid black; padding: 14px; text-align: center;">Rollno.</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid black; padding: 14px; text-align: center;">Sahil</td>
      <td style="border: 1px solid black; padding: 14px; text-align: center;">Sanskrit</td>
      <td style="border: 1px solid black; padding: 14px; text-align: center;">1</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 14px; text-align: center;">Aradhana</td>
      <td style="border: 1px solid black; padding: 14px; text-align: center;">Sanskrit</td>
      <td style="border: 1px solid black; padding: 14px; text-align: center;">2</td>
    </tr>
    <tr>
      <td style="border: 1px solid black; padding: 14px; text-align: center;">Apeksha</td>
      <td style="border: 1px solid black; padding: 14px; text-align: center;">Maths</td>
      <td style="border: 1px solid black; padding: 14px; text-align: center;">3</td>
    </tr>
  </tbody>
</table>
<br><br>
<h1>Attributes of td tag.</h1>

    <ol>
        <li>rowspan:- merge multiple rows.</li>
        <li>colspan:- merge multiple columns.</li>
    </ol>
    
  <style>
    table {
      width: 100%;
      border-collapse: collapse;
      table-layout: fixed;
    }

    table, th, td {
      border: 1px solid black;
    }

    th, td {
      padding: 14px;
      text-align: center;
    }
  </style>
</head>
<body>

  <h2>Example:-</h2>

  <table>
    <thead>
      <tr>
        <th>Subject</th>
        <th>Name</th>
        <th>Rollno.</th>
      </tr>
    </thead>
    <tbody>
      <!-- rowspan="2" merges this cell across 2 rows vertically -->
      <tr>
        <td rowspan="2">Sanskrit</td>
        <td>Sahil</td>
        <td>1</td>
      </tr>
      <!-- Notice there are only 2 <td> tags here because "Sanskrit" covers the first column -->
      <tr>
        <td>Aradhana</td>
        <td>2</td>
      </tr>
      <tr>
        <td>Maths</td>
        <td>Apeksha</td>
        <td>3</td>
      </tr>
      <!-- colspan="3" merges this cell across all 3 columns horizontally -->
      <tr>
        <td colspan="3">Total Students: 3</td>
      </tr>
    </tbody>
  </table>

</body>
</html>
```

---

## 6. Marquee Tag (`<marquee></marquee>`)
* Used for scrolling text, images, headings, or paragraphs across the webpage.
* It is a **Block-level element**.

### Mandatory Attributes
1. **`direction`:** Defines the scrolling direction. Takes **4 values**:
   * `left` (default)
   * `right`
   * `up`
   * `down`
2. **`behavior`:** Defines how the content scrolls. Takes **3 values**:
   * **`scroll`:** Follows one direction—starts from one edge, and when it reaches the opposite edge, restarts from the beginning (e.g., left to right, then restarts from left).
   * **`slide`:** Follows one direction and **stops** once it reaches the opposite edge.
   * **`alternate`:** Follows **bi-directional** movement—whenever it reaches an end, it bounces back in the opposite direction.

### Optional Attributes
* **`bgcolor`:** Sets the background color for the marquee tag.
* **`height`:** Sets the height of the marquee tag.
* **`loop`:** Defines the number of iterations (times) the text will scroll.
* **`scrollamount`:** Defines the speed of the scrolling text:
  * **Default value:** `6`.
  * **Less than `6`:** Decreases scrolling speed.
  * **Greater than `6`:** Increases scrolling speed.
  * **Negative value:** Falls back to the default value `6`.
  * **`0`:** Stops scrolling completely.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Marquee Tag</title>
</head>
<body>
    <h1>Marquee Tag</h1>
    <ol>
      <li>Marquee tag is used for scrolling the text and we can scroll text, image, heading, paragraph, etc</li>
      <li>Marquee is a Block Level Element and it takes 2 attributes:- 
        <ol>
          <li>Direction:- used for defining direction of the scroll. It takes 4 values:- 
            <ol>
              <li>left</li>
              <li>right</li>
              <li>up (height also should be mentioned)</li>
              <li>down (height also should be mentioned)</li>
            </ol>
          </li>
          <li>Behaviour:- it defines the behaviour of the scroll. It has 3 types:- 
            <ol>
              <li>scroll:- follows one direction i.e starts from one direction and when reached the edge then again starts from the first position.</li>
              <li>slide:- Starts from one direction and whenever it reaches to the end it will stop.</li>
              <li>alternate:- It is bidirectional. when reached to the end will bounce back in oppsite direction.</li>
            </ol>
          </li>
      </ol>
      </li>
    </ol>

    <h2>Optional Attribute</h2>
    <ol>
      <li>bgcolor:- sets the background color to the marquee. It is depricated.</li>
      <li>height:- It sets the height for the marquee.</li>
      <li>loop:- Defines the iteration of the scrolling text.</li>
      <li>scrolamount
        <ol>
          <li>Defines the Speed of the marquee tag.</li>
          <li>Default value:- 6 and if the value is less than 6 then it will decrease the value and if the value is more than 6 it will increase the value.</li>
          <li>If the value is negative then it will consider the default values.</li>
          <li>If the value is zero then it will not scroll.</li>
        </ol>
      </li>
    </ol>

    <!-- 1. Left (Default: moves from right to left) -->
    <!-- i) bgcolor: Sets the background color -->
  <marquee bgcolor="yellow" direction="left" >This text scrolls to the LEFT</marquee>

  <!-- 2. Right (Moves from left to right) -->
  <marquee direction="right">This text scrolls to the RIGHT</marquee>

  <!-- 3. Up (Moves from bottom to top; height helps show vertical movement) -->
     <!-- ii) height: Sets the vertical height of the marquee area -->
  <marquee bgcolor="cyan" direction="up" height="100px">This text scrolls UP</marquee>

  <!-- 4. Down (Moves from top to bottom) -->
  <!-- iii) loop: Sets how many times the text scrolls (stops after 2 times) -->
  <marquee direction="down" height="60px" bgcolor="lightgreen" loop="2">This text scrolls DOWN</marquee>

    <!-- 1. Slide: Scrolls in once and stops permanently when it hits the opposite edge -->
  <marquee behavior="slide">1. Slide: Moves once and stops at the edge</marquee>

  <!-- 2. Scroll (Default): Continuously loops around from one side to the other -->
  <!-- iv) scrollamount: Controls speed (Default is 6) -->
  <marquee behavior="scroll" scrollamount="8">2. Scroll: Loops continuously across the screen</marquee>

  <!-- 3. Alternate: Bounces back and forth between the left and right edges -->
  <marquee behavior="alternate">3. Alternate: Bounces back and forth</marquee>

    
</body>
</html>
```

---

## 7. Multimedia Tags

### i) Image Tag (`<img />`)
* Displays an image on the webpage.
* **Attributes:** `src` (image path/URL) and `alt` (fallback text). *(Note: `controls` does not apply to `<img>`, only `<audio>` and `<video>`).*

### ii) Audio Tag (`<audio></audio>`)
* Embeds audio playback into a webpage.
* **Attributes:**
  1. **`src`:** Defines the source path/URL of the audio file.
  2. **`controls`:** Displays play/pause buttons, volume, and playback speed controls.
  3. **`autoplay`** *(Optional)*: Plays the audio/video automatically when the page loads.
  4. **`muted`** *(Optional)*: Mutes the sound of the audio/video by default.
  5. **`loop`** *(Optional)*: Plays the audio/video continuously in a loop.

### iii) Video Tag (`<video></video>`)
* Embeds video playback into a webpage.
* **Attributes:** Takes `src` and `controls`, along with optional attributes `autoplay`, `muted`, and `loop`.

### iv) Iframe Tag (`<iframe></iframe>`) *(Important)*
* Used for displaying **one webpage inside another webpage**.
* **Attributes:**
  1. **`src`:** URL or path of the webpage to embed.
  2. **`frameborder`:** Takes `0` or `1`:
     * `0` *(Default)*: No border around the frame.
     * `1`: Displays a border around the frame.
  3. **`height` / `width`:** Used to set the dimensions of the frame.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Multi Media tag</title>
</head>
<body >
    <ol>
        <li>img tag:- It is used for displaying the image on the webpage and it takes 2 attributes:-
            <ol>
                <li>src</li>
                <li>controls</li>
                <li>Example:- <br><br>
                 <!-- src specifies the image file path; alt gives alternative text if the image fails to load -->
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRyB9F4FOOGkZUCe0wOhSr5qskIYHp3VElpmRlqqSxkyA&s=10" alt="Student Photo" width="300" height="300" >
                </li>
            </ol>
            <br>
        </li>
        <li>audio tag:- It is used for displaying the audio on the webpage and it takes 2 attributes:- 
            <ol>
                <li>src</li>
                <li>controls</li>
                <li>Example:- <br><br>
                

                <!-- Basic audio with src and controls (play, pause, volume, speed) -->
                <audio src="ironman.mp3" controls></audio>
                <br><br>
                  <!-- Audio with optional attributes: autoplay, muted, and loop -->
                <audio src="ironman.mp3" controls autoplay muted loop></audio>
                <br><br>

                </li>
            </ol>
        </li>
        <li>video tag:- It is used for displaying the video on the webpage and it takes src and controls attribute and we can also pass autoplay, muted, loop attributes.
            Example:-
            <br><br> 
              <!-- Basic video with src and controls -->
                <video src="CarDrift.mp4" controls width="400" height="250"></video>

                <br><br>

                <!-- Video with optional attributes: autoplay, muted, and loop -->
                <video src="CarDrift.mp4" controls autoplay muted loop width="400" height="250">
        </li>

        <li>iframe tag:- 
            <ol>
                <li>It is used for displaying one webpage inside another.It takes 2 attributes:- <ol>
                    <li>src</li>
                    <li>frameborder</li>
                </ol>
            </li>
                <li>frameborder has 2 values either 0 or 1. If the value is 0 it will not provide any border to the iframe and it is default value and if the value is 1 then it will provide border to the iframe.</li>
                <li>Example:-
                    <br><br>
                     <!-- frameborder="0" removes the border (default) -->
                       
                        <iframe width="560" height="315" src="https://www.youtube.com/embed/MELLnA3azNk?si=f_KCCJTMAXdY5R1s" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

                        <br><br>

                        <!-- frameborder="1" adds a visible border around the embedded webpage -->
                    
                        <iframe width="560" height="315" src="https://www.youtube.com/embed/MELLnA3azNk?si=f_KCCJTMAXdY5R1s" title="YouTube video player" frameborder="1" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
                </li>
            </ol>
        </li>
    </ol>
    <h2>Attributes</h2>
    <ol>
        <li>src :- src defines the source.</li>
        <li>controls:- attribute is used to provide play and pause button, volume along with the playback speed.</li>
        <li>autoplay:- This attribute is used for running the audio and video automatically.</li>
        <li>Mutted:- It is used for mutting the sound of the audio and video.</li>
        <li>loop:- It is used for running the audio and video continously.</li>
    </ol>
</body>
</html>
```

### Practical Embeds & Icons
* **How to Embed Google Maps:**
  1. Go to the Google Maps website and search for the location.
  2. Select the location, click **Share**, and choose the **Embed a map** tab.
  3. Copy the provided `<iframe>` HTML code and paste it inside the `<body>` section of your HTML file.
* **How to Embed a YouTube Video:**
  1. Go to YouTube and open the desired video.
  2. Right-click on the video player and select **Copy embed code**.
  3. Paste the code into the `<body>` of your HTML file.
* **Font Awesome (CDN Icons):**
  * **Font Awesome** is a built-in icon library that provides thousands of icons via a **CDN (Content Delivery Network)** link—allowing you to access external library resources without downloading or installing them locally.
  * **How to Insert Icons in HTML:**
    1. Go to the Font Awesome CDN / library website and copy the CDN `<link>` tag (select the second link tag).
    2. Paste the CDN `<link>` tag inside the **`<head>`** of your HTML document.
    3. Go to the Font Awesome Icons website, search for and select an icon, copy its HTML `<i>` snippet, and paste it inside the **`<body>`** of your HTML document.

---

## 8. HTML Forms (`<form></form>`)
* `<form>` is used for collecting input data from users and is a **Block-level element**.
* **Attributes of `<form>`:**
  1. **`action`:** Redirects to another page where the user submits the data; takes a **file path** or backend endpoint URL as its value.
  2. **`method`:** Defines how form data is sent; takes **2 values**:
     * **`get`:** Always displays the submitted data in the browser **URL**.
     * **`post`:** Does **not** display the submitted data in the browser **URL** (more secure).

### Input Tag (`<input>`)
* Used for taking user input; it is an **Inline-level element** (void element).
* **Key Attributes:**
  1. **`type`:** Defines the type of input field (e.g., `text`, `password`, `email`, `number`, `file`, etc.).
  2. **`name`:** Creates the key/container name for the input field data when submitted.
  3. **`id`:** Must be unique; links the input to a `<label>` or targets it in CSS/JS.
* **Additional Attributes:**
  * **`required`:** Makes an input field mandatory before the form can be submitted.
  * **`placeholder`:** Displays hint text inside the input field before the user types.

### Additional Form Elements & Controls

#### 1) Button Tag (`<button></button>`)
* `<button>` is used for displaying a clickable button on the webpage.
* It takes the **`type`** attribute, which accepts values like:
  * **`submit`:** Used for **submitting the form data**.
  * **`reset`:** Used for **resetting (clearing) the input field values**.

#### 2) Label Tag (`<label></label>`)
* Used for displaying a text label for an input field.
* Takes the **`for`** attribute, whose value **must match the `id` value** of the corresponding `<input>` element.

#### 3) Textarea Tag (`<textarea></textarea>`)
* Used for displaying a larger multi-line input field.
* **Key Attributes:**
  * **`rows` and `cols`:** Define the number of rows and columns (accept numeric values).
  * **`style="resize: none;"`:** Prevents the user from resizing or changing the size of the textarea.

#### 4) Radio Buttons & Checkboxes (`<input type="radio">` & `<input type="checkbox">`)
* **`radio`:** Allows the user to select only a **single option** from a group.
* **`checkbox`:** Allows the user to select **multiple options** at the same time.
* **Important Rules:**
  * The **`name` attribute must be the same** for all `<input>` tags in the same radio or checkbox group.
  * It is **mandatory to use the `value` attribute** on each field because it stores the actual value sent inside the form container.

#### 5) Select Dropdown (`<select></select>`)
* `<select>` is used for creating a dropdown menu.
* Inside `<select>`, use **`<option>`** tags along with the **`value`** attribute to display each choice.
* **Option Attributes:**
  * **`selected`:** Sets the default pre-selected option in the dropdown.
  * **`hidden`:** Hides a specific option from the dropdown list.
  * **`disabled`:** Disables an option or field so it is visible, but the user cannot select it.

#### 6) Datalist Tag (`<datalist></datalist>`)
* Used for creating a **searchable input field** paired with a list of suggested options.
* **How it works:**
  1. Use an `<input>` tag with the **`list`** attribute to display the search field.
  2. Give the `<datalist>` tag an **`id`** attribute, and populate its options using `<option value="...">`.
  3. To connect the `<datalist>` and `<input>` field, the **`list` attribute value must match the `id` attribute value** (`list="value"` = `id="value"`).

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form</title>
</head>
<body>
    <h1>Forms</h1>
    <ol>
        <li>It is used for collecting the data from the users and it is a Block Level Element.</li>
        <li>Form Tag takes 2 attributes:-
            <br>
            <ol>
                <li>action:- It is used to redirect to another page where the users submit's the data and we should provide "file path" as a value for action attribute.</li>
                <li>method:- It takes 2 attributes:- 
                    <br><ol>
                        <li>get:- It will always pass the data in the url</li>
                        <li>post:- It will not pass any value in the url</li>
                    </ol>
                </li>
            </ol>
        </li>
        <li>for taking the user input we should use input field and it is a inline level element.</li>
        <li>Example:- <br>
            <h2>Example for get</h2>
        <form action="Example" method="get">

            <label for="fname">Write your first name.</label>
            <input type="text" name="fname" id="fname">
            <button type="submit">Submit</button>
            
        </form>
        <br>
            <h2>Example for post</h2>
        <form action="Example" method="post">

            <label for="fname">Write your first name.</label>
            <input type="text" name="fname" id="fname">
            <button type="submit">Submit</button>
            
        </form>
        
        </li>
    </ol>

    <br><br>
    <h1>Input tag.</h1>
    <ol>
        <li>It takes 3 Attributes:- <br>
            <ol>
                <li>type :- defines type of input field and it can take the value like:- text, password, email, number, file, etc.</li>
                <li>name :- It is used for creating the container for the input field</li>
                <li>id :- It must be unique.</li>
            </ol>
        </li>
        <li>It can take attributes like required, placeholder.
            required is used for making any input type as a mandatory and placeholder is used  for providing the text within the input field.
        </li>
        <li>Example:- <br>
            <label for="name">Enter your full name</label>
        <input type="text" id="name" name="fullname">
        </li>
    </ol>
    <br><br>
    <h1>Button tag</h1>
    <ol>
        <li>It is used for displaying the button on the webpage.</li>
        <li>It takes type attribute and the values are submit and reset.</li>
        <li>reset is used for reseting the input field value.</li>
        <li>submit is used for submitting the form data.</li>
        <li>Example:- 
            <br>
            <form action="example">
                <label for="cname">college name:</label>
                <input type="text" name="college name" id="cname">
                <button type="reset">Reset</button>
                <button type="submit">Submit</button>
            </form>
        </li>
    </ol>
    <br><br>
    <h1>label Tag</h1>
    <ol>
        <li>It is used for displaying the text label for the input field and it takes one attribute for</li>
        <li>for attribute value should be same has id value.</li>
        <li>Example:- 
            <br>
            <form action="example">
                <label for="sname">school name:</label>
                <input type="text" name="School name" sd="cname">
            </form>
        </li>

    </ol>
    <br><br>
    <h1>textarea tag</h1>
    <ol>
        <li>It is used to display input field bigger in size and it take 2 attributes rows and cols attribute</li>
        <li>rows defines no. of rows and cols defines number of columns and we should pass number as a value.</li>
        <li>style = "resize: none" is used for not resizing or not changing the size of textarea</li>
        <li>Example:- <br>
        <textarea name="address" id="add" cols="50" rows="10" style="resize: none;">Address</textarea> 
        <!-- here the address will be already filed in the textarea. -->
        </li>
    </ol>
    <br><br>
    <h1>radio and checkbox</h1>
    <ol>
        <li>radio will always allow us to select single option but by using the check box we can select multiple options at the same time.</li>
        <li>name attribute should be same for all the input tags in the case of radio and checkbox.</li>
        <li>It is mandatory to use value attribute for each and every field because it is used for storing the value inside the container.</li>
        <li>Example1:- <br>
        <form action="example1">
            <pre>Choose your Gender</pre>
            <input type="radio" id="male" name="gender" value="male">
            <label for="male">Male</label>
            <input type="radio" id="female" name="gender" value="female">
            <label for="female">Female</label>
            <input type="radio" id="Others" name="gender" value="Others">
            <label for="Others">Others</label>
            <button type="submit">Submit</button>
        </form>
        </li>
        <li>Example2:-
            <form action="example2">
                 <pre>Choose your Gender</pre>
            <input type="checkbox" id="male" name="gender" value="male" checked>
            <label for="male">Male</label>
            <input type="checkbox" id="female" name="gender" value="female">
            <label for="female">Female</label>
            <input type="checkbox" id="Others" name="gender" value="Others">
            <label for="Others">Others</label>
            <button type="submit">Submit</button>
            </form>
        </li>
    </ol>
    <br><br>
    <h1>Select</h1>
    <ol>
        <li>Select tag is used for creating the dropdown and for displaying option we can use option tag along with value attribute and for seting default values and options we use selected attribute.</li>
        <li>hidden attribute is used for hiding specific values.</li>
        <li>disabled attribute is used for making any field as disabled i.e it will display the option but user cannot select it.</li>
        <li>Example:- 
            <br>
            <form action="Example3" method="get">
                <label for="Skills">Select your skills</label>
                <select name="skill" id="Skills">
                    <option value="harworking" selected>Harworking</option>
                    <option value="listening">Listening</option>
                    <option value="Leadership" disabled>Leadership</option>
                    <option value="Speaking" hidden></option>
                </select>
                <button type="submit">Submit</button>
            </form>
        </li>
    </ol>

    <br><br>
    <h1>Datalist</h1>
    <ol>
        <li>datalist is used for creating a search field along with a list option and it takes id attribute and for displaying the search field we use input tag along with list attribute</li>
        <li>for displaying options in the datalist we use option tag along with values.</li>
        <li>for making connections between datalist and input field list value must be equivalent to id value</li>
        <li>Example:- 
            <br>
            <form action="example4" method="get">
    <label for="course-search">Search or type your department:</label>
    
    <!-- <input> with 'list' attribute matching the datalist's 'id' -->
    <input type="text" id="course-search" name="department" list="dept-list" placeholder="Start typing...">

    <!-- <datalist> with 'id' matching the input's 'list' value -->
    <datalist id="dept-list">
      <option value="Computer Science">
      <option value="Electronics">
      <option value="Electrical">
      <option value="Civil">
      <option value="Mechanical">
    </datalist>
    <button type="submit">Submit</button>
  </form>
        </li>
    </ol>
</body>
</html>
```
---

## 9. Semantic Tags *(Important)*
* **Semantic tags** were introduced in **HTML5** and are used to improve **Search Engine Optimization (SEO)**.
* Semantic tags are **Block-level elements**.
* They help developers **understand the meaning and purpose of a tag** just by reading its name, making code easier to read and debug.
* They are also essential for **web accessibility testing** (making websites accessible to every user, including screen readers).
* **Examples of Semantic Tags:**
  * `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<figcaption>`, `<footer>`, etc.

