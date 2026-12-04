# Experiment 5: JavaScript Fundamentals

## Aim

To understand and implement basic **JavaScript concepts** including arrays, objects, functions, string methods, and basic operations such as adding, reading, and updating data.

## Technologies Used

- HTML5
- JavaScript
- Browser Developer Console

## File Structure

```text
Experiment5/
│
├── index.html
├── script.js
└── script2.js
```

## Description

This experiment demonstrates fundamental JavaScript concepts and operations. The results of the JavaScript programs are displayed using the **browser console**.

---

## 1. Arrays

An array is used to store multiple values in a single variable.

```javascript
const fruits = ['Apple', 'Banana', 'Mango'];
fruits.push('Orange');
```

The experiment demonstrates:

- Creating an array
- Accessing array values
- Adding elements using `push()`

---

## 2. Objects

JavaScript objects store data in the form of **key-value pairs**.

```javascript
const student = {
    name: 'John Doe',
    age: 20,
    course: 'Backend Development'
};
```

Object properties can be accessed using dot notation:

```javascript
student.name
```

---

## 3. Functions

Functions are reusable blocks of code that perform a particular task.

```javascript
function greet(name) {
    return `Hello, ${name}! Welcome to Backend Development Lab.`;
}
```

The function accepts a name as an argument and returns a greeting message.

---

## 4. String Methods

The experiment also demonstrates commonly used JavaScript string methods.

```javascript
const str = "Backend Development";

str.toUpperCase();
str.toLowerCase();
str.split(" ");
```

### Methods Used

- `toUpperCase()` – converts the string to uppercase.
- `toLowerCase()` – converts the string to lowercase.
- `split()` – divides a string into an array of substrings.

---

## 5. Array Operations

Basic **Add, Read, and Update** operations are performed on an array.

```javascript
let items = ['Node', 'Express'];

items.push('MongoDB');   // Add
console.log(items[0]);   // Read
items[0] = 'Node.js';    // Update
```

This demonstrates how JavaScript arrays can be modified dynamically.

---

## 6. Object Operations

Basic operations are also performed on JavaScript objects.

```javascript
let user = {
    name: "John",
    role: "Dev"
};

user.age = 25;              // Add
console.log(user.name);     // Read
user.role = "Senior Dev";   // Update
```

This demonstrates how object properties can be added, accessed, and modified.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/Tanvig/BackendDevelopment.git
```

2. Navigate to:

```text
Backend Lab/Experiment5
```

3. Open `index.html` in a web browser.

4. Open the browser's **Developer Tools** by pressing `F12`.

5. Select the **Console** tab to view the JavaScript output.

> `index.html` currently links to `script.js`. `script2.js` contains the additional demonstrations of string methods and Add/Read/Update operations.

## Learning Outcomes

After completing this experiment, we are able to:

- Understand basic JavaScript syntax.
- Create and manipulate arrays.
- Create and access JavaScript objects.
- Define and call functions.
- Use common JavaScript string methods.
- Perform add, read, and update operations on arrays.
- Perform add, read, and update operations on objects.
- Display and inspect program output using the browser console.

## Repository

[BackendDevelopment Repository](https://github.com/Tanvig/BackendDevelopment)

---

**Course:** Backend Development  
**Experiment:** 5  
**Topic:** JavaScript Fundamentals – Arrays, Objects, Functions and Methods
