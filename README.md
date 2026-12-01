# CSS-Basic
# HTML & CSS – Lists and CSS Selectors

## 📌 Project Overview
This project demonstrates the use of HTML lists and CSS selectors, including descendant selectors and pseudo-classes, to style specific elements without using inline CSS, IDs, or classes.

## 🎯 Concepts Covered

- HTML Unordered Lists (`<ul>`)
- HTML Ordered Lists (`<ol>`)
- List Items (`<li>`)
- Mark Tag (`<mark>`)
- External CSS Styling
- Descendant Selector
- Direct Child Selector
- CSS Pseudo-classes (`:first-child`, `:last-child`)

## 📁 Project Structure

```text
HTML-CSS-Lists/
│
├── index.html
├── style.css
└── README.md
```

## 💻 Implementation

### 1. HTML
- Created an unordered list with two list items.
- Added hyperlinks to Wikipedia and Google.
- Used the `<mark>` tag to highlight the word "here".
- Created an ordered list with five list items.

### 2. CSS
Used external CSS to style the HTML elements.

**Descendant Selector:**
```css
ul mark {
    background-color: yellow;
    color: black;
}
```

**Styling individual list items using pseudo-classes:**
```css
ul li:first-child mark {
    background-color: yellow;
    color: black;
}

ul li:last-child mark {
    background-color: blue;
    color: white;
}
```

## 🧠 Key Learnings

1. Difference between ordered and unordered lists.
2. How to create hyperlinks using the `<a>` tag.
3. How to highlight text using the `<mark>` tag.
4. Difference between descendant (` `) and direct child (`>`) selectors.
5. How to use `:first-child` and `:last-child` pseudo-classes.
6. How to style HTML elements without using IDs or classes.

## 🚀 How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in any web browser.
4. Observe the styled lists and highlighted hyperlinks.

## 🛠️ Technologies Used

- HTML5
- CSS3

---

**Author:** Sushmitha Anappindi
