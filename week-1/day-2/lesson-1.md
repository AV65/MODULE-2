# Lesson 7 - Understanding the JavaScript Document Object Model (DOM) 

## Learning Objectives

- Understand what the Document Object Model (DOM) is.
- Learn how to select and manipulate HTML elements using the DOM.
- Recognize the importance of the DOM in web development.

## Introduction to the DOM 🧠

The Document Object Model (DOM) is a programming interface for web documents. It represents the structure of a document as a tree of objects. JavaScript can interact with the DOM to create dynamic web pages.

### What is the DOM?

The DOM is an object-oriented representation of the web page, which can be modified with a scripting language like JavaScript. It allows you to access and change the content, structure, and style of a document.

- Watch [Introduction to the DOM](https://www.youtube.com/watch?v=VIDEO_ID_HERE) to learn more.


## Selecting Elements

You can use various methods to select elements from the DOM:

### `getElementById`

Selects a single element by its ID.

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.getElementById('title');
        console.log(title); // Output: <h1 id="title">Hello, World!</h1>
    </script>
</body>
</html>
```

- Watch [Introduction to the DOM](https://www.youtube.com/watch?v=VIDEO_ID_HERE) to learn more.


### `getElementsByClassName`

Selects all elements with a specified class name.

```html
<!DOCTYPE html>
<html>
<body>
    <p class="text">First paragraph.</p>
    <p class="text">Second paragraph.</p>
    <script>
        const texts = document.getElementsByClassName('text');
        console.log(texts.length); // Output: 2
    </script>
</body>
</html>
```

### `getElementsByTagName`

Selects all elements with a specified tag name.

```html
<!DOCTYPE html>
<html>
<body>
    <div>First div</div>
    <div>Second div</div>
    <script>
        const divs = document.getElementsByTagName('div');
        console.log(divs.length); // Output: 2
    </script>
</body>
</html>
```

### `querySelector`

Selects the first element that matches a specified CSS selector. This method is recommended because it can used to get elements based on ID, ClassName or TagName.

#### By ID:

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.querySelector('#title');
        console.log(title); // Output:  <h1 id="title">Hello, World!</h1>
    </script>
</body>
</html>
```

#### By Class Name:

```html
<!DOCTYPE html>
<html>
<body>
    <h1 class="title">Hello, World!</h1>
    <script>
        const title = document.querySelector('.title');
        console.log(title); // Output: <h1 class="title">Hello, World!</h1>
    </script>
</body>
</html>
```

#### By Tag Name:

```html
<!DOCTYPE html>
<html>
<body>
    <h1>Hello, World!</h1>
    <script>
        const title = document.querySelector('h1');
        console.log(title.textContent); // Output: Hello, World!
    </script>
</body>
</html>
```

### `querySelectorAll`

Selects all elements that match a specified CSS selector.

```html
<!DOCTYPE html>
<html>
<body>
    <p class="text">First paragraph.</p>
    <p class="text">Second paragraph.</p>
    <script>
        const texts = document.querySelectorAll('.text');
        console.log(texts.length); // Output: 2
    </script>
</body>
</html>
```

- Watch [The Query Selector](https://www.youtube.com/watch?v=VIDEO_ID_HERE) to learn more.


### Manipulating Elements

You can manipulate elements by changing their content, style, or attributes.

#### Changing Content

Using `textContent`:

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.getElementById('title');
        title.textContent = 'Hello, JavaScript!';
    </script>
</body>
</html>
```

Result:

```html
<h1 id="title">Hello, JavaScript!</h1>
```

Using `innerHTML`:

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.getElementById('title');
        title.innerHTML = '<span>Hello, JavaScript!</span>';
    </script>
</body>
</html>
```

Result:

```html
<h1 id="title"><span>Hello, JavaScript!</span></h1>
```

#### Changing Style

```html
<!DOCTYPE html>
<html>
<body>
    <h1 id="title">Hello, World!</h1>
    <script>
        const title = document.getElementById('title');
        title.style.color = 'red';
    </script>
</body>
</html>
```

#### Changing Attributes

```html
<!DOCTYPE html>
<html>
<body>
    <a id="link" href="https://example.com">Visit Example</a>
    <script>
        const link = document.getElementById('link');
        link.href = 'https://newsite.com';
        link.textContent = 'Visit New Site';
    </script>
</body>
</html>
```

Result:
```html
<a id="link" href="https://newsite.com">Visit New Site</a>
```

### Adding and Removing Elements

You can also add or remove elements from the DOM.

#### Adding Elements

```html
<!DOCTYPE html>
<html>
<body>
    <div id="container"></div>
    <script>
        const container = document.getElementById('container');
        const newElement = document.createElement('p');
        newElement.textContent = 'New paragraph';
        container.appendChild(newElement);
    </script>
</body>
</html>
```

Result:
```html
<div id="container">
    <p>New paragraph</p>
</div>
```

#### Removing Elements

```html
<!DOCTYPE html>
<html>
<body>
    <p id="text">This is a paragraph.</p>
    <script>
        const text = document.getElementById('text');
        text.remove();
    </script>
</body>
</html>
```

Result:
```html
<body>
    <!-- The paragraph element has been removed from the DOM -->
</body>
```

### Why the DOM Matters

- The DOM allows you to create dynamic and interactive web pages.

- It enables real-time updates and changes to the content without reloading the page.

- It is essential for building modern web applications.

## Learn More

Watch these videos for a better understanding of the DOM:

- [Introduction to the DOM](https://www.youtube.com/watch?v=VIDEO_ID_HERE)

- [Manipulating the DOM with JavaScript](https://www.youtube.com/watch?v=VIDEO_ID_HERE)

- [Parent, Sibling and Child Nodes](https://www.youtube.com/watch?v=VIDEO_ID_HERE)

- Read more about the DOM on [W3Schools](https://www.w3schools.com/js/js_htmldom.asp).

### You're on your way to mastering the DOM in JavaScript! 🚀 Practice selecting and manipulating elements to enhance your web development skills! 💻