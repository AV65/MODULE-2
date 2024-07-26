# Lesson 1 - Introduction to TypeScript

## Learning Objectives

- Understand what TypeScript is and why it is used.
- Learn the basic syntax and features of TypeScript.
- Explore how TypeScript enhances JavaScript development.

## Introduction

TypeScript is a strongly typed superset of JavaScript that adds static types to the language. Developed by Microsoft, TypeScript helps developers catch errors early in the development process, making code more reliable and maintainable. It compiles to plain JavaScript, which means it can run in any environment that JavaScript can.

## What is TypeScript?

TypeScript extends JavaScript by adding types. Types allow you to define the shape of your data and catch errors at compile-time rather than at runtime. This leads to more robust and readable code.

### Key Benefits of TypeScript

- **Static Typing**: TypeScript adds optional static types to JavaScript, enabling you to catch type-related errors at compile-time.
- **Enhanced IDE Support**: With TypeScript, IDEs can provide better autocompletion, navigation, and refactoring.
- **Improved Maintainability**: TypeScript helps you write more maintainable code by making it easier to understand and reason about.

## Setting Up TypeScript

To start using TypeScript, you need to install it. You can do this globally via npm:

```bash
npm install -g typescript
```

Then, you can create a TypeScript file (`.ts` extension) and compile it to JavaScript using the TypeScript compiler (`tsc`).

### Example: Hello World in TypeScript

1. Create a file named `hello.ts`.

```typescript
function greet(name: string): string {
  return `Hello, ${name}!`;
}

const user = 'World';
console.log(greet(user));
```

2. Compile the TypeScript file to JavaScript.

```bash
tsc hello.ts
```

This will generate a `hello.js` file that you can run using Node.js.

```bash
node hello.js
```

## Basic TypeScript Features

### 1. Types

TypeScript allows you to explicitly specify types for variables, function parameters, and return values.

```typescript
let isDone: boolean = false;
let count: number = 42;
let name: string = 'TypeScript';

function add(a: number, b: number): number {
  return a + b;
}
```

### 2. Interfaces

Interfaces define the shape of an object. They are used for type-checking the structure of objects.

```typescript
interface User {
  name: string;
  age: number;
}

const user: User = {
  name: 'Alice',
  age: 25,
};
```

### 3. Classes

TypeScript supports classes and object-oriented programming features.

```typescript
class Person {
  name: string;

  constructor(name: string) {
    this.name = name;
  }

  greet(): string {
    return `Hello, ${this.name}!`;
  }
}

const person = new Person('Bob');
console.log(person.greet());
```

### 4. Generics

Generics allow you to create reusable components that work with any data type.

```typescript
function identity<T>(arg: T): T {
  return arg;
}

const number = identity<number>(42);
const word = identity<string>('Hello');
```

## Using TypeScript with Existing JavaScript Projects

You can gradually adopt TypeScript in an existing JavaScript project by renaming your `.js` files to `.ts` and fixing any type errors. TypeScript's type inference can help you get started without requiring you to annotate every variable.

### Example: Migrating a JavaScript File to TypeScript

1. **JavaScript file (`example.js`)**:

```javascript
function sayHello(name) {
  return `Hello, ${name}!`;
}

const user = 'TypeScript';
console.log(sayHello(user));
```

2. **TypeScript file (`example.ts`)**:

```typescript
function sayHello(name: string): string {
  return `Hello, ${name}!`;
}

const user: string = 'TypeScript';
console.log(sayHello(user));
```

## Conclusion

TypeScript is a powerful tool that brings static typing to JavaScript, helping you catch errors early and write more maintainable code.

### You're on your way to mastering TypeScript! 🚀 Keep experimenting and integrating! 💻

## Learn More (OPTIONAL)

- Watch this [TypeScript tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9gNhFQgS4edYLqP7LkZcFMN) to see TypeScript in action