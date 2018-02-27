[Reference](https://medium.com/@utatti/call-apply-and-bind-in-javascript-685655a79734)
video https://www.youtube.com/watch?v=TU3l1adbOEc
# Function
JavaScript has functional language.A function in java script is an first class object which has a function type.

{{{var func = function () {};}}}
{{{typeof func;}}}
{{{//function}}}

call, apply and bind methods are defined in the prototype of functions. It means, the methods can be called in every function.

{{{Object.getPrototypeOf(func).hasOwnProperty('bind')}}}
{{{// true}}}

# What happens when a function’s called
When a function is called, usually with parentheses in JavaScript, JavaScript creates a new scope and works as we’ve defined it. However, one hidden variable in the scope which may be unfamiliar to some developers would be receiver.Receiver is an object which receives the function call, or calls the function. We can refer to it with a this variable in funtions.