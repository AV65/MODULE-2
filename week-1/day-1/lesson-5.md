# Lesson 6 - Mastering `map`, `filter`, and `reduce` Methods in JavaScript 🌐

## Learning Objectives

- Understand what `map`, `filter`, and `reduce` methods are and their syntax.

- Learn how to use these methods to manipulate arrays.

- Recognize the differences and use cases for each method.

## Introduction to `map`, `filter`, and `reduce` Methods 🧠

The `map`, `filter`, and `reduce` methods are powerful array methods in JavaScript. They allow for efficient manipulation and transformation of arrays.

### `map` Method

The `map` method creates a new array populated with the results of calling a provided function on every element in the calling array.

```javascript

const numbers = [1, 2, 3, 4];

const doubled = numbers.map(num => num * 2);

console.log(doubled); // Output: [2, 4, 6, 8]

```

#### Explanation:

#### `map` Method:

- The `numbers` array contains the original numbers.

- The `doubled` array is created by mapping each number to its double using the `map` method.

- Each element in `numbers` is passed to the arrow function `num => num * 2`, resulting in a new array of doubled values.

### `filter` Method

The `filter` method creates a new array with all elements that pass the test implemented by the provided function.

```javascript

const numbers = [1, 2, 3, 4];

const greaterThanTwo = numbers.filter(num => num > 2);

console.log(greaterThanTwo); // Output: [3, 4]

```

#### Explanation:

#### `filter` Method:

- The `numbers` array contains the original numbers.

- The `greaterThanTwo` array is created by filtering out numbers less than or equal to 2 using the `filter` method.

- Each element in `numbers` is passed to the arrow function `num => num > 2`, resulting in a new array of numbers greater than 2.

### `reduce` Method

The `reduce` method executes a reducer function (that you provide) on each element of the array, resulting in a single output value.

```javascript

const numbers = [1, 2, 3, 4];

const sum = numbers.reduce((total, num) => total + num, 0);

console.log(sum); // Output: 10

```

#### Explanation:

#### `reduce` Method:

- The `numbers` array contains the original numbers.

- The `sum` variable is created by reducing the array to a single value, which is the sum of all elements.

- The `reduce` method takes a reducer function `(total, num) => total + num` and an initial value `0`.

- The reducer function accumulates each value into `total`, resulting in the final sum.

### Why `map`, `filter`, and `reduce` Matter

- These methods provide a concise and functional way to manipulate arrays.

- They help in writing cleaner and more readable code.

- They are essential tools for functional programming in JavaScript.

## Learn More

Watch [Map, Filter & Reduce EXPLAINED in JavaScript](https://www.youtube.com/watch?v=8MoElay6dWU) for a better understanding of `map`, `filter`, and `reduce` methods

Also watch these videos on:
- [Filter]()
- [Map]()
- [Reduce]()
- [Sort]()
- [Chaining Methods]()


### You're on your way to mastering array manipulation in JavaScript! 🚀 Practice using `map`, `filter`, and `reduce` to enhance your coding skills! 💻