# Cache Invalidation Quiz
### 
* What is the functional programming? **Functional programming is a programming paradigm — a style of building the structure and elements of computer programs that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data**
* True or False? When data is immutable, its state cannot change after it’s created. **True**
* You can't change an immutable object. What can you do instead of changing it if it is needed? **Create a new object with the new value.**
* What is a square function? **It is a pure function that always have the same output with given the same input.**
* What is a referential transparent function. **It is a function consistently yields the same result for the same input**
* How can you formalize referential transparency simply for functions? **referential transparency = pure functions + immutable data**  
* What is the idea of functions as first-class entities? **The idea is that functions are a treated as values and used as data.**
* What can Functions as first-class entities do? **they can refer to it from constants and variables; can pass it as a parameter to other functions and can return it as result from other functions**
* What are the higher-order functions? **They are the functions that takes one or more functions as arguments, or**
**returns a function as its result**
* What is the idea of reduce function? **The idea of reduce function is to receive a function and a collection, and return a value created by combining the items.**
* Which method does transform a collection by applying a function to all of its elements and building a new collection from the returned values?  **map function method **
* What  for is Refactoring JavaScript? **Performance and Readability**
* How many static methods are thers in the Promise class? 5
* **There are 5 static methods of Promise class:**
* * **Promise.all(promises) –** waits for all promises to resolve and returns an array of their results. If any of the given promises rejects, then it becomes the error of Promise.all, and all other results are ignored.
* * **Promise.allSettled(promises) (recently added method) –** waits for all promises to settle and returns their results as array of objects with: 
* * * state: "fulfilled" or "rejected"
* * * value (if fulfilled) or reason (if rejected).
* * **Promise.race(promises) –** waits for the first promise to settle, and its result/error becomes the outcome.
* * **Promise.resolve(value) –** makes a resolved promise with the given value.
* * **Promise.reject(error) –** makes a rejected promise with the given error.


