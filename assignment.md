# JS-Assignment 28-Oct-2025
---

## Introduction to JavaScript

### 1. Open any website &rarr; right-click &rarr; Inspect &rarr; Console &rarr; type: `document.title`
#### *Ans*
![screenshot-1](./images/Screenshot-1.png)

### 2. Try: `alert("Hello From Sheryians")`
#### *Ans*
![screenshot-2](./images/Screenshot-2.png)

### 3. Write one line in your own words: "If *HTML* is *skeleton*, *CSS* is *clothes* — what is *JS*?"
#### *Ans*
If HTML is skeleton, CSS is cloths then JS is like nervous system or brain.
It tell the elements of webpage what to do when interacted with user or not.

### 4. Write one example of where you've seen *JS* being used (*like popup, animation, etc.*)
#### *Ans*
I seen Js in Animation, Toaster, Cursor Trail, Texts and many more.

__*Like for example*__

![animation](./images/animation.gif)

The Sliding animation that we get after clicking a button.
It all happened because of **JavaScript**

---

## Linking JavaScript Files

### 1. Create an *HTML* file and link *JS* file
#### *Ans*
1. Created `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```

2. Created `app.js` and then linked to `index.html` using `script tag`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
    <script src="app.js"></script>
</body>
</html>
```
   
### 2. In `app.js`, write: `console.log("connected!")`
#### *Ans*
In `app.js` we typed -
```js
console.log("connected");
```
And as output we got -

![screenshot-3](./images/Screenshot-3.png)

### 3. Move the `script tag` to the section and see what happens
#### *Ans*
After moving `script tag` to the section -
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script src="app.js"></script>
</head>
<body>

</body>
</html>
```
Because of this now we can't access html elements effectively because html doesn't load at first and our script started early and trying to access those elements those are not loaded yet.

### 4. Try Using `defer`
```html
<script defer src="script1.js"></script>
<script defer src="script2.js"></script>
```

#### *ANS*
After using `defer` in `script tag` -
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script defer src="app.js"></script>
</head>
<body>

</body>
</html>
```
By using `defer` in `script tag` in `head` section we can make js load and html load simultaneously. And removes all the problem that we were getting above like accessing the element that doesn't loaded. 

---

## Running JS in Browser Console

### 1. Open Console and type: `2 + 2`
#### *Ans*
After Opening Console via DevTools and typing `2 + 2` we got -

![screenshot-4](./images/Screenshot-4.png)

### 2. Type: `alert("Hi")`
#### *Ans*
After typing -

```js
alert("Hi")
```

We got an alert-

![screenshot-5](./images/Screenshot-5.png)

### 3. Try: `prompt("Your name?")`
#### *Ans*
After Typing -

```js
prompt("Your name?")
```

We got an prompt box in which I typed my name `Harsh Gajrani`-

![screenshot-6](./images/Screenshot-6.png)

### 4. Type: `let city = "Bhopal"; city`
#### *Ans*
After typing -
```js
let city = "Bhopal";
city;
```

We got `"Bhopal"` as output -

![screenshot-7](./images/Screenshot-7.png)

---

## Variables and Keywords (`var`, `let`, `const`)

### 1. Declare your name using all three: `var a = "Harsh"; let b = "Sheryians"; const c = "School";`

#### *Ans*
We declared a, b, and c as follows -
```js
var a = "Harsh";
let b = "Himanshu";
const c = "BSK";
```

### 2. Try reassigning them: `a = "Updated"; b = "Updated"; c = "Updated";`
#### *Ans*
After reassigning a, b, and c -
```js
a = "Harshita";
b = "Himanshi";
c = "Central";
```
from
```js
var a = "Harsh";
let b = "Himanshu";
const c = "BSK";
```
We got an error for reassigning value in constant c

![screenshot-8](./images/Screenshot-8.png)

### 3. Create a variable inside curly braces `{}` using `let` and log it outside.
#### *Ans*
Code for this -
```js
{
    let a = "HI";
}
console.log(a);
```

### 4. Predict output before running.
#### *Ans*

We will get an error of `a` variable is not defined. We get ths because let is `block scoped` so its reach is only under curly braces if defined in braces. Outside braces we can't use variable created with `let` keyword in braces. 

![screenshot-8](./images/Screenshot-9.png)

### 5. Write three examples where `const` is useful (like PI, baseURL, etc.)
#### *Ans*
We can use `const` to hold values like -
1. Elements like head, using `querySelector`
2. For holding fixed values for mathematical calculations like *discount*, *gravity*, etc.
3. *Timestamp* for animations.

---

## Logging and Interaction (`console`, `alert`, and `prompt`)

### 1. Log name, age, and city using `console.log`, `console.info`, and `console.warn`.
#### *Ans*
After typing the following code -
```js
let name = "Harsh";
let age = 22;
let city = "Chittorgarh";

console.log(name);
console.info(age);
console.warn(city);
```
We will get -

![screenshot-10](./images/Screenshot-10.png)

### 2. Use `prompt` to take user's name &rarr; `alert` a welcome message.
#### *Ans*
After typing the following code -
```js
let name = prompt("What's your name?");
alert(`Welcome ${name}`);
```
We will get -

![output-1](./images/output-1.gif)

### 3. Log `typeof` of user's input.
#### *Ans*
After typing the following code -
```js
let name = prompt("What's your name?");
console.log(typeof(name));
```
We will get -

![screenshot-11](./images/Screenshot-11.png)

`string` as the type of our variable `name` via user input.

### 4. Try: `let age  = prompt("Enter age:"); console.log(age + 5);` observe what happens.
#### *Ans*
After typing the following code -
```js
let age = prompt("Enter age?");
console.log(age + 5);
```
After giving value `22` to `age` in `prompt` we got -

![screenshot-12](./images/Screenshot-12.png)

So, Reason we got 225 is because by default prompt take input as string not number. And the operation we given `age + 5` in the end converted to `"22" + 5`. And as we know `+` also do concatenation as well as addition. In our case one operand converted to string that's `"22"` which caused concatenation. Hence we got output `225` as result of concatenation.

To get result as "27" we have to use `parseInt()` as shown below -
```js
let age = parseInt(prompt("Enter age?"));
console.log(age + 5);
```
Then we will get output `27`, if we put `age` value `22` as number -

![screenshot-13](./images/Screenshot-13.png)

`parseInt()` converts our `age` variable into `number` or `int`. Hence we get `27` as result by having addition between `age + 5` which is `22 + 5`.

## Working with Strings

### 1. Type `let msg = "I love Sheryians";`
#### *Ans*
Code we typed for this -
```js
let msg = "I love Sheryians";
```

### 2. Try `msg.slice(2, 6)` and predict the result.
#### *Ans*
After doing -
```js
msg.slice(2,6);
```

The result we will get will be -
```bash
"love"
```
In this we sliced string from a index to other index by using `slice()`. In this we selected a index from where we have to slice and then selected number of steps or indexes we have to go. Hence we gets our sliced string.

### 3. Try `msg.split(" ")` and count words.
#### *Ans*
After doing -
```js
msg.split(" ");
```

The result we will get will be -
```bash
[ 'I', 'love', 'Sheryians' ]
```
An `Array` of three members having there words `'I'`, `'love'`, `'Sheryians'`.

In this we used `split()` to split the string with desired character we want to slice. For example we can split string with available characters, numbers, symbols and space present in the respected string only. The characters, numbers, symbols, etc that are not present in the string can't be used to split that string. If you still do nothing will happen because that characters is not in respected string.


### 4. Try `msg.replace("love", "study at")`
#### *Ans*
After doing -
```js
msg.replace("love", "study at");
```

The result we will get will be -

```bash
I study at Sheryians
```

`replace()` is used to replace a word or character from the string. If string have two or more same words in it only the first word will get replaced; others will be left out. To replace all we have to use `replaceAll()` it will replace all the matching words present in string.

### 5. Template string example: ``let name = "Harsh"; console.log(`Hey ${name}, welcome to JS!`);``
#### *Ans*
Code for this -
```js
let name = "Harsh";
console.log(`Hey ${name}, welcome to JS!`);
```

The result we will get will be -

```bash
Hey Harsh, welcome to JS!
```

Template string is used to make string more reliable and easy to work with. Removing the most common problem of unnecessary concatenation while doing mathematical operation.

### 6. Check if `msg.includes("love")`
#### *Ans*
Code for this -
```js
msg.includes("love")
```

The result we will get will be -
```bash
true
```

In this we used `includes()` tells us if string have this value or not. It gives us answer in `true` if value is found or `false` if value is not found.

## Statements and Semicolons

### 1. Remove semicolon and check if code still runs.
#### *Ans*
Code for this -
```js
let a = 1
let b = 2
console.log(a, b)
```

The Result we will get will be -
```bash
1 2
```
Removing `;` doesn't affected our code that much. Because JS gives us freedom to use `;` on our will. But for good practice always use `;`. Reason we didn't get error is because we typed next statement in next line. And that's why our code worked without error.

### 2. Combine two statements in one line and see if it breaks.
#### *Ans*
Code for this -
```js
let a = 1 let b = 2
```
This will give us the error -

![screenshot-14](./images/Screenshot-14.png)

To correct it we can either do
```js
let a = 1
let b = 2
```
or
```js
let a = 1; let b = 2;
```
or
```js
let a = 1, b = 2
```
These are some ways you can resolve error. Still always use `;` to terminate the line.

### 3. Write three console.log statements without semicolons and predict output.
#### *Ans*
Code for this -
```js
console.log("A")
console.log("B")
console.log("C")
```
Output will be -
```bash
A
B
C
```

## Comments

### 1. Write your name as a `single-line comment`.
#### *Ans*
Code for this -
```js
// Harsh Gajrani
```

### 2. Write a three line `comment` explaining what your code does.
#### *Ans*
Code for this -
```js
let name = "Harsh Gajrani";
// Here we have a variable made by let keyword
// Our variable is 'name'
// And variable is containing value "Harsh Gajrani" which is a string
```

### 3. Hide one `console.log` using comment and check output.
#### *Ans*
Code for this -
```js
// console.log("HIHI");
```

The Result for this -
```bash

```
Output is black because comments are skipped by the compiler/interpreter in the process.

## Expressions vs Statements
### 1. Type `5 + 10` (expression).
#### *Ans*
Code for this -
```js
5 + 10;
```

### 2. Type `let x = 10;` (statement).
#### *Ans*
```js
let x = 10;
```

### 3. Which one gives a value immediately?
#### *Ans*
`5 + 10;` will give value immediately because its straight up an operation. There's no variable to store it so it just calculate and give answer there only.

### 4. Try: `let y = (5 + 10) * 2; console.log(y);`
#### *Ans*
Code for this -
```js
let y = (5 + 10) * 2;
console.log(y);
```

Result will be -
```bash
30
```

### 5. Write one line explaining the difference between both.
#### *Ans*
A `expression` produces up a value instantly like for example `5 + 10`. But a `statement` doesn't necessarily produces up value directly like for example `let x = 10`. To see value of x we have to console.log() it.

## Data Types

### 1. `let age = 25; let name = "Harsh"; let isStudent = true; let skills = ["JS", "HTML"]; let user = {city: "Bhopal"}; let x = null; let y; let z = Symbol("id");`
#### *Ans*
Code for this -
```js
let age = 25;
let name = "Harsh";
let isStudent = true;
let skills = ["JS", "HTML"];
let user = { city: "Bhopal" };
let x = null;
let y;
let z = Symbol("id");
```

### 2. Log `typeof` each variable.
#### *Ans*
Code for this -
```js
let age = 25;
let name = "Harsh";
let isStudent = true;
let skills = ["JS", "HTML"];
let user = { city: "Bhopal" };
let x = null;
let y;
let z = Symbol("id");

console.log(`typeof age -> ${typeof(age)}`);
console.log(`typeof name -> ${typeof(name)}`);
console.log(`typeof isStudent -> ${typeof(isStudent)}`);
console.log(`typeof skills -> ${typeof(skills)}`);
console.log(`typeof user -> ${typeof(user)}`);
console.log(`typeof x -> ${typeof(x)}`);
console.log(`typeof y -> ${typeof(y)}`);
console.log(`typeof z -> ${typeof(z)}`);
```
Result after using `typeof()` for each variable -
```bash
typeof age -> number
typeof name -> string
typeof isStudent -> boolean
typeof skills -> object
typeof user -> object
typeof x -> object
typeof y -> undefined
typeof z -> symbol
```

### 3. Change one value and recheck `typeof`
#### *Ans*
Code for this -
```js
let x = "hi" * 2;
console.log(`typeof x -> ${typeof(x)}`);
```

Result we will get -
```bash
typeof x -> number
```

### 4. Try adding a number and string together.
#### *Ans*
Code for this -
```js
let x = "hi" + 2;
console.log(`x -> ${x}`);
```

Result we will get -
```bash
x -> hi2
```
If we add string and a number in the end result will come on the basis of concatenation not the addition.

## Special Values

### 1. Log `1 / 0`, `0 / 0`, `Number("abc")`, and `undefined + 1`
#### *Ans*
Code for it -
```js
console.log(1 / 0);
console.log(0 / 0);
console.log(Number("abc"));
console.log(undefined + 1);
```

### 2. Write what appears (`Infinity`, `NaN`, etc.)
#### *Ans*
Result will be -
```bash
Infinity
NaN
NaN
NaN
```

### 3. Write one line explaining when to use null vs undefined.
#### *Ans*
We use `null` when we know this variable will get value in future so we just give it a value like `null`. On other hand `undefined` is given automatically by js itself if we don't give any value to variable. We can give `undefined` by ourselves too. 

## Primitive vs Reference

### 1. `let x = 5; let y = x; y = 10; console.log(x, y);`
#### *Ans*
Code for this -
```js
let x = 5;
let y = x;
y = 10;
console.log(x, y);
```

Result will be -
```bash
5 10
```
### 2. `let obj1 = {name: "Harsh"}; let obj2 = obj1; obj2.name = "Sheryians"; console.log(obj1.name);`
#### *Ans*
Code will be -
```js
let obj1 = {
  name: "Harsh",
};
let obj2 = obj1;
obj2.name = "Sheryians";
console.log(obj1.name);
```

Result will be -
```bash
Sheryians
```

### 3. Observe which one changes together.
#### *Ans*
`let obj1 = { name: "Harsh", }; let obj2 = obj1;` will change together.

### 4. Draw memory boxes on paper to visualize difference.
#### *Ans*
For `let x = 5; let y = x; y = 10;`

![screenshot-15](/images/Screenshot-15.png)

For `let obj1 = {name: "Harsh"}; let obj2 = obj1;`

![screenshot-16](/images/Screenshot-16.png)