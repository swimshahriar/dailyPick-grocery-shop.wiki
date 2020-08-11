We will use **JSDoc** for documentation. JSDoc is a markup language used to annotate JavaScript source code files. Using comments containing JSDoc, programmers can add documentation describing the application programming interface of the code they're creating. Here are the steps of using JSDoc:

### 1.

For using JSDoc, we have to install the 'JSDoc' npm package by executing `npm i -D jsdoc`. After that, we will see the dev package in the `package.json`.

```
"devDependencies": {
    "jsdoc": "^3.6.5"
  }
```

### 2.

After installing **jsdoc**, we have to create a config file for **jsdoc**. And for that, we have to create `jsdoc.json` file in the root directory. In that we can write the default configuration:

```
{
  "source": {
    "include": ["src"],
    "includePattern": ".js$",
    "excludePattern": "(node_modules/|docs)"
  },
  "plugins": ["plugins/markdown"],
  "templates": {
    "cleverLinks": true,
    "monospaceLinks": true
  },
  "opts": {
    "recurse": true,
    "destination": "./docs/",
    "tutorials": "./tutorials",
    "readme": "./README.md"
  }
}

```

### 3.

Then we have to edit the `package.json` file. In there we have to create a **script**. For that we have to write:

```
"scripts": {
    "doc": "jsdoc -c jsdoc.json"
  }
```
Now whenever we need to regenerate our documentation site, we just have to execute `npm run doc`. And it will create a documentation website.

### 3.

For creating a **object** with **String**, **Number**, **Array** we will have to use the following pattern: <br/>

```
/**
 * Student Info
 * @type {{id: number, name: string, grade: Array<number>}}
 */
const studentInfo = {
  id: 1,
  name: 'shahriar',
  grade: [100, 98, 35, 49, 59],
};
```

### 4.

For creating a custom **Object**, we have to use the following pattern: <br/>

```
/**
 * A student object
 * @typedef {object} Student
 * @property {number} id - Student id
 * @property {string} name - Student name
 * @property {number} [age] - Student age (optional)
 * @property {boolean} isActive - Student is active/not active
 */

/**
 * @type {Student}
 */
const student = {
  id: 1,
  name: 'shahriar',
  age: 23,
  isActive: true,
};
```

### 5.

For creating a **class** that receives an **object** and also have a **Function**, we have to use the following pattern: <br/>

```
/**
 * Person Class
 */
class Person {
  /**
   *
   * @param {object} personObject - person object
   */
  constructor(personObject) {
    /**
     * @property {string} name - person name
     */
    this.name = personObject.name;
    /**
     * @property {number} age - person age
     */
    this.age = personObject.age;
  }

  /**
   * @property {Function} greet - Greet with name and age
   * @returns void
   */
  greet() {
    console.log(`Hello, I am ${this.name} and I am ${this.age} years old.`);
  }
}
```

**For more info, visit [JSDoc.](https://jsdoc.app/index.html)**
