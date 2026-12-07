# JavaScript Lesson 2

In this Lesson, you are going to practice operators, and conditionals using Js.

## 2.0 Project Setup

- create index.html, add the boilerplate (`html`, `head`, & `body` tags)
- create index.js
- in index.html, add the `script` tag to end of the `body` tag with the source pointing to index.js
- check to ensure Js is logging

## 2.1 Operators

Read the Comparison & Arithmetic & Logical operators sections of this article: [Comparison & Arithmetic & Logical operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators)

- use the modulo `%` and strict equal operator (`===`) to log a boolean (`true`/`false`) value for each of the following questions:
  - is 29580 a multiple of 6
  - is 392 a multiple of 8
  - is 1875 a multiple of 3
  - is 27938 a multiple of 39
  - is 677312 a multiple of 76
- create a function - `distance` with parameters `x1`, `y1`, `x2`, `y2` that logs the distance between two points ($\sqrt{(x2-x1)^2 + (y2-y1)^2}$). Keep in mind that $x^{1/2}$ === $\sqrt{x}$
- create index.js
- in index.html, add the `script` tag to end of the `body` tag with the source pointing to index.js
- in index.js, try adding `console.log('Hello World');`
- open the debug panel, make sure 'Hello World' is logged in the console

## 2.2 Conditionals

Read the You can have it on one condition! & if...else statements sections of this article: [You can have it on one condition! & if...else statements](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Conditionals)

Watch this video: [JavaScript if else](https://youtu.be/IsG4Xd6LlsM?si=P7cMbmsp6DcaFHtx)

- define a variable `x`, assign it the value of `10`
- log `x` in the console
- assign `x` the value of `20`
- log `x` in the console again after `20` is assigned to it
- define a constant `hoursInDay`, assign it the value of `24`
- try to assign `hoursInDay` the value of `12`, notice the error (delete line after)
- define a variable `y`, assign it the value of `"text"`
- define a variable `z`, assign it the value of `true`
- log `typeof(x)`, `typeof(y)`, and `typeof(z)`
- assign `x` the value of `"twenty"`
- log `typeof(x)` again

## 2.3 Application

Create a function - `is_even` with a parameter - `num`, that returns `true` if argument is even and `false` if it is odd.
