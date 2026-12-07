# JavaScript Lesson 2

In this Lesson, you are going to practice operators, and conditionals using Js.

## 2.0 Project Setup

- create index.html, add the boilerplate (`html`, `head`, & `body` tags)
- create index.js
- in index.html, add the `script` tag to end of the `body` tag with the source pointing to index.js
- check to ensure Js is logging

## 2.1 Operators

Read the Comparison & Arithmetic & Logical operators sections of this article: [Comparison & Arithmetic & Logical operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators)

- use the modulo `%` and strict equal operator `===` to log a boolean (`true`/`false`) value for each of the following questions:
  - is 29580 a multiple of 6
  - is 394 a multiple of 8
  - is 1875 a multiple of 3
  - is 27938 a multiple of 39
  - is 677312 a multiple of 76
- create a function - `distance` with parameters `x1`, `y1`, `x2`, `y2` that logs the distance between two points ($`\sqrt{(x2-x1)^2 + (y2-y1)^2}`$). Keep in mind that $`x^{1/2}`$ === $`\sqrt{x}`$
- using comments (`//`) state the boolean (`true`/`false`) value of the following. You can check your answers after by logging the expressions
  - `true && false`
  - `true || false`
  - `true && (!false)`
  - `(true && false) && (true && true)`
  - `(true || false) && (false || true)`
  - `(!true) || (false && true)`
  - `!(true && false)`
  - `(5 > 7) || (3 > -1)`
  - `(8!==3) && (false || true)`
  - `((4 >= -5) === false) !== (true && false)`

## 2.2 Conditionals

Read the You can have it on one condition! & if...else statements sections of this article: [You can have it on one condition! & if...else statements](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Conditionals)

Watch this video: [JavaScript if else](https://youtu.be/IsG4Xd6LlsM?si=P7cMbmsp6DcaFHtx)

- create a function - `findVal` with a parameter `val` that logs if `val` is greater than, less than, or equal to 0
  - call `findVal` with arguments `10`. `-10`, and `0` respectively
- create a function - `hello_world` with a parameter `word` that logs `"hello world"` by adding `"hello "` or `" world"` depending on if the argument is `"hello"` or `"world"` to log `"hello wold"` regardless

## 2.3 Application

Create a function - `is_even` with a parameter - `num`, that returns `true` if argument is even and `false` if it is odd.

Create a function - `game` with parameters - `p1`, `p2` that logs `p1 wins`, `p2 wins`, or `draw` based on the outcome of rock, paper, scissors. Call `game` with arguments `"rock", "paper"`, `"paper", "paper"`, and `"scissors", "paper"` respectively. Make sure the functions logs the correct outcome for each.
