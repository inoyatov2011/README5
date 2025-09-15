## What is a recursion
Recursion is a fundamental programming concept involving a function repeatedly calling itself
until it reaches a specific end condition. It's like a puzzle where you keep breaking the problem
into smaller pieces until you solve it.

---

For example, consider a function that calculates the factorial of a given number. The
factorial of a number is the product of all the positive integers from 1 to that number.
For example, the factorial of 5 is 5 x 4 x 3 x 2 x 1, which equals 120.

---

In this example, the factorial() function calls itself with n - 1 until it reaches
the base case of n == 1. Once the base case is reached, the function starts
returning values back up the call stack until the original call is completed
and returns the final result

---


## Example of working recursion
In this example, the factorial() function calls itself with n - 1 until it reaches the base case of n == 1. Once the base case is
reached, the function starts returning values back up the call stack until the original call is completed and returns the final
result.

---

A recursive function function must have a condition to stop calling itself. Otherwise function is
called indefinetelly.

Once the condition is met, the function stops calling itself. This called the base condition

---

First, you need a base condition num === 0.

You also need the recursive call
findFactorial(num - 1) to ensure the number
keeps reducing at each call when you pass a
new parameter of n-1.

Then you multiply the result with the previous
number num * findFactorial(num - 1) until the
base condition is met.

---

## Closure
Closure is the combination of a function bundled together (enclosed) with references to its
surrounding state (the lexical enviroment). In other words a closure gives you access to an
outer functions scope from an inner function

---

A closure is a function that remembers its outer variables and
can access them. In some languages, this is not possible, or
the function must be written in a special way to create a
closure.

---

## Closure empower you to:
Encapsulate Data: You can encapsulate variables
within a function’s scope, preventing unintended
modifications and global namespace pollution.
This encapsulation is vital for building
maintainable and scalable applications.

Create Private Variables: Closures allow you to
create variables that are not directly accessible
from outside the function, enhancing data privacy
and security.