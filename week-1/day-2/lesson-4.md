# Lesson 4 - Adding a Hamburger Menu for Mobile View 🍔

## Learning Objectives

- Understand the importance of a hamburger menu for mobile views.

- Learn how to implement a hamburger menu using HTML, CSS, and JavaScript.

- Recognize best practices for creating responsive navigation.

## Introduction to Hamburger Menus 🧠

A hamburger menu is a type of button typically used to open a side navigation drawer. It's a popular choice for mobile views as it saves space and improves user experience by hiding the navigation links until they are needed.

### What is a Hamburger Menu?

A hamburger menu consists of three horizontal lines that resemble a hamburger. When clicked, it toggles the visibility of a navigation menu, which is often hidden off-screen in mobile view.

## Creating a Hamburger Menu

Here's a step-by-step guide to adding a hamburger menu to your website.

### HTML Structure

The HTML structure includes a header, a navigation menu, and a button for the hamburger menu.

#### HTML (`index.html`):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hamburger Menu Example</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>My Website</h1>
        <button id="menuToggle" class="menu-toggle">&#9776;</button>
        <nav id="navMenu" class="nav-menu">
            <ul>
                <li><a href="#">Home</a></li>
                <li><a href="#">About</a></li>
                <li><a href="#">Services</a></li>
                <li><a href="#">Contact</a></li>
            </ul>
        </nav>
    </header>
    <script src="script.js"></script>
</body>
</html>
```

### Styling the Menu

Use CSS to style the menu and make it responsive.

#### CSS (`styles.css`):

```css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #333;
    color: white;
    padding: 10px 20px;
}

.menu-toggle {
    font-size: 24px;
    background: none;
    border: none;
    color: white;
    cursor: pointer;
    display: none;
}

.nav-menu {
    display: flex;
}

.nav-menu ul {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
}

.nav-menu li {
    margin-left: 20px;
}

.nav-menu a {
    text-decoration: none;
    color: white;
}

@media (max-width: 768px) {
    .menu-toggle {
        display: block;
    }

    .nav-menu {
        display: none;
        flex-direction: column;
        width: 100%;
    }

    .nav-menu ul {
        flex-direction: column;
    }

    .nav-menu li {
        margin: 10px 0;
    }
}
```

### JavaScript for Toggle Functionality

Use JavaScript to add the functionality for toggling the menu visibility.

#### JavaScript (`script.js`):

```javascript
const menuToggle = document.getElementById('menuToggle');
const navMenu = document.getElementById('navMenu');
menuToggle.addEventListener('click', () => {
    navMenu.classList.toggle('active');
});
```

### Explanation of the Code

#### HTML:

- The `header` contains a heading, a button for the hamburger menu, and a `nav` element for the navigation menu.

- The `button` with the ID `menuToggle` contains the hamburger icon (`&#9776;`).

- The `nav` element with the ID `navMenu` contains an unordered list of navigation links.

#### CSS:

- Basic styles are applied to the body and header.

- `.menu-toggle` styles the hamburger button and hides it on larger screens.

- `.nav-menu` is styled to be a flex container.

- Media queries are used to adjust the layout for smaller screens, showing the hamburger button and hiding the navigation menu by default.

#### JavaScript:

- The `menuToggle` and `navMenu` elements are selected.

- An event listener is added to the `menuToggle` button to toggle the `active` class on the `navMenu` when the button is clicked, thereby showing or hiding the menu.

### Why Hamburger Menus Matter

- Hamburger menus improve the usability of websites on mobile devices.

- They help save screen space and make navigation more accessible.

- Proper implementation enhances the overall user experience on mobile devices.

## Learn More

Watch these videos for a better understanding of creating hamburger menus in JavaScript:

- [How to Create a Responsive Hamburger Menu](https://www.youtube.com/watch?v=VIDEO_ID_HERE)

- [Responsive Navigation Menu](https://www.youtube.com/watch?v=VIDEO_ID_HERE)

### You're on your way to mastering responsive navigation in JavaScript! 🚀 Practice these techniques to enhance your web development skills! 💻