# Contents

- [Variables](#variables)
- [Functions](#functions)
- [Classes](#classes)
- [Components](#components)
- [Methods](#methods)
- [Private](#private)
- [Files](#files)
- [Directories](#directories)
- [Notes](#notes)

# Variables

> Always start off declaring variables with **const**
>
> If the value needs to change, go back and change it to **let**

```js
// meaningful name
const variableName = "value";

// boolean (is, are, has,...)
let isBoolean = true;

// constant
const VARIABLE_NAME = "unchanged value";
```

# Functions

```js
// prefix with a verb (get, set, fetch, push, apply, calculate, compute, post,...)
function getName() {}
```

# Classes

```js
class ClassName {}

const cn = new ClassName();
```

# Components

```js
function ComponentName(parameter) {}
```

# Methods

```js
class ClassName {
  constructor() {}

  // same rules as JS functions
  getMethod() {}
}
```

# Private

```js
// _ in front of a var/func/method
const _privateVariable = "value";
function _getPrivateFunction() {}
```

# Files

```js
// JS frontend - components (PascalCase)
- components/
--- user/
------ UserProfile.js

// JS backend (kebab-case)
- routing/
--- user-route.js

// reference naming
import ComponentFile from './ComponentFile';

const componentInstance = <ComponentFile />;
```

# Directories

```js
// JS frontend - components (PascalCase)
- components/
  - ComponentName/

// JS backend (kebab-case)
- services/
  - service-name/
```

---

# **Notes**

- Spaces around Operators ( = + - \* / )
  ```js
  const x = y + z;
  const myArray = ["A", "BC"];
  ```
- Code indentation (2 spaces instead of Tab)
  ```js
  function getVariable(parameter) {
    return parameter;
  }
  ```
- Object rules

  - Place the opening bracket on the same line as the object name.
  - Use colon plus one space between each property and its value.
  - Use quotes around string values, not around numeric values.
  - Do not add a comma after the last property-value pair.
  - Place the closing bracket on a new line, without leading spaces.
  - Always end an object definition with a semicolon.

  ```js
  const person = {
    firstName: "John",
    lastName: "Doe",
    age: 50,
    eyeColor: "blue"
  };

  // or

  const person = {firstName: "John", lastName: "Doe", age: 50, eyeColor: "blue"};
  ```

- Line length < 80

### Reference

- [React Airbnb Style](https://airbnb.io/javascript/react/)
- [Folder structures to organize React project](https://reboot.studio/blog/folder-structures-to-organize-react-project/)
