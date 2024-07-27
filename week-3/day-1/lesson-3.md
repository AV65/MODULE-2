# Lesson 3 - Introduction to Webpack

## Learning Objectives

- Understand what Webpack is and why it is used.
- Learn the basic concepts and features of Webpack.
- Explore how to set up and configure Webpack for a JavaScript project.

## Introduction

Webpack is a powerful and flexible module bundler for JavaScript applications. It takes modules with dependencies and generates static assets representing those modules. Webpack simplifies the process of bundling and optimizing assets like JavaScript, CSS, and HTML, making it a crucial tool for modern web development.

## What is Webpack?

Webpack is a static module bundler for JavaScript applications. When Webpack processes an application, it recursively builds a dependency graph that includes every module the application needs, then packages all those modules into one or more bundles.

### Key Benefits of Webpack

- **Module Bundling**: Webpack bundles various assets like JavaScript, CSS, and HTML into a single output file.
- **Code Splitting**: Webpack can split code into smaller chunks, which can be loaded on demand.
- **Hot Module Replacement**: Webpack can replace, add, or remove modules while an application is running without a full reload.
- **Optimization**: Webpack provides various optimization features like minification, tree shaking, and lazy loading.

## Setting Up Webpack

To start using Webpack, you need to install it and create a basic configuration file.

### Installing Webpack

Install Webpack and Webpack CLI via npm:

```bash
npm install --save-dev webpack webpack-cli
```

### Creating a Basic Configuration

Create a `webpack.config.js` file in the root of your project. This file will contain the configuration for Webpack.

```javascript
const path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
  mode: 'development',
};
```

#### Explanation:

- **Entry**: The entry point indicates which module Webpack should use to begin building out its internal dependency graph.
  - `entry: './src/index.js',`: The entry point is `src/index.js`.

- **Output**: The output property tells Webpack where to emit the bundles it creates and how to name these files.
  - `filename: 'bundle.js',`: The output filename is `bundle.js`.
  - `path: path.resolve(__dirname, 'dist'),`: The output directory is `dist`.

- **Mode**: The mode tells Webpack to use its built-in optimizations accordingly.
  - `mode: 'development',`: Sets the mode to development for easier debugging.

### Example: Basic Webpack Setup

1. **Project Structure**:

```
my-webpack-project
│
├── src
│   └── index.js
├── dist
│   └── index.html
├── webpack.config.js
└── package.json
```

2. **Source File (`src/index.js`)**:

```javascript
const message = 'Hello, Webpack!';
console.log(message);
```

3. **HTML File (`dist/index.html`)**:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Webpack Example</title>
</head>
<body>
    <script src="bundle.js"></script>
</body>
</html>
```

### Building the Project

Run Webpack to bundle the project:

```bash
npx webpack
```

This will generate the `bundle.js` file in the `dist` directory.

## Advanced Webpack Features

### 1. Loaders

Loaders allow Webpack to process other types of files beyond JavaScript, such as CSS, images, and more.

#### Example: Adding a CSS Loader

1. Install the necessary loader:

```bash
npm install --save-dev style-loader css-loader
```

2. Update `webpack.config.js`:

```javascript
const path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
  mode: 'development',
  module: {
    rules: [
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader'],
      },
    ],
  },
};
```

3. Create a CSS file (`src/styles.css`):

```css
body {
  background-color: lightblue;
}
```

4. Import the CSS file in `index.js`:

```javascript
import './styles.css';

const message = 'Hello, Webpack!';
console.log(message);
```

### 2. Plugins

Plugins extend Webpack's functionality. They can be used for tasks like bundle optimization, asset management, and injection of environment variables.

#### Example: Using the HtmlWebpackPlugin

1. Install the plugin:

```bash
npm install --save-dev html-webpack-plugin
```

2. Update `webpack.config.js`:

```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
  mode: 'development',
  module: {
    rules: [
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader'],
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
    }),
  ],
};
```

3. Move `dist/index.html` to `src/index.html` and update its content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Webpack Example</title>
</head>
<body>
    <script src="bundle.js"></script>
</body>
</html>
```

### 3. Development Server

Webpack Dev Server provides a simple web server and the ability to use live reloading.

1. Install the development server:

```bash
npm install --save-dev webpack-dev-server
```

2. Update `webpack.config.js`:

```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
  mode: 'development',
  module: {
    rules: [
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader'],
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
    }),
  ],
  devServer: {
    contentBase: path.join(__dirname, 'dist'),
    compress: true,
    port: 9000,
  },
};
```

3. Start the development server:

```bash
npx webpack serve
```

## Conclusion

Webpack is a powerful tool that helps you bundle and optimize assets for your JavaScript applications. It provides a modular and flexible approach to managing dependencies and builds, making it an essential tool for modern web development.

### You're on your way to mastering Webpack! 🚀 Keep experimenting and integrating! 💻