# The Call Stack and Debugging Quiz
### 
* What is a call stack? **It is a mechanism for an interpreter like the JavaScript interpreter in a web browser to keep track of its place in a script that calls multiple functions — what function is currently being run and what functions are called from within that function****It is a data structure that uses the Last In, First Out (LIFO) principle to temporarily store and manage function invocation (call).**
* In Asynchronous JavaScript what do we have ? **A callback function, an event loop, and a task queue.**
* What is LIFO method? **Last in First out**
* How can you describe Temporarily store? **When a function is called, the function, its parameters, and variables are pushed into the call stack to form a stack frame. This stack frame is a memory location in the stack. The memory is cleared when the function returns as it is pop out of the stack.**
* What causes a stack overflow? **A stack overflow occurs when there is a recursive function (a function that calls itself) without an exit point. The browser (hosting environment) has a maximum stack call that it can accomodate before throwing a stack error.**
* Why do Reference errors occurs?**It occurs when you try to use a variable that is not yet declared you get this type os errors.**
* Why do Syntax errors occur? **They occur when you have something that cannot be parsed in terms of syntax, like when you try to parse an invalid object using JSON.parse.**
* Why do Range errors occurs? **if you try to manipulate an object with some kind of length and give it an invalid length , they occur**
* What do Type errors occurs ? **They occur when the types (number, string and so on) you are trying to use or access are incompatible, like accessing a property in an undefined type of variable.**


