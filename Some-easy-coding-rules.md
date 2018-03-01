These coding rules are a way to learn some good coding habits and, at the same time, help reviewers to understand what you're doing for both correcting you and learning.

## General

* There is nothing but ES6. That means var is wrong. For loops are wrong. The function word is wrong. This applies to the 99% of the situations where you want to use them (there are exceptions, obviously).
* Use const for everything. If eslint throws an error, try to change things in a way that works with const.
* Remember that Objects and Arrays declared as const cannot be reassigned, but can be modified.
```
const obj = { hello: "world", love = "hurts"}
obj = { love = "hurts" } --- WRONG
delete obj.hello --- RIGHT
```
## Loops

* If you want to use a for loop to iterate through an array, check this link for an alternative. You can usually use one of these in 99% of the situations.
[JS Array Iterations](https://gist.github.com/ljharb/58faf1cfcb4e6808f74aae4ef7944cff)

## Functions

* Use arrow functions everywhere (functions, callback functions, ecc) unless you need "this" not to be binded to the scope.
* Functions should have a comment with the following structure:
```
############
  Function Hello //Function name
  Logs 'Hello' in the console // Function description. It answers the question "What does it do?"
  Params: None // The arguments you pass to the function
  Returns: Nothing // What your function returns
############
const hello = () => {
  console.log('Hello!')
}
```
* The aforementioned comment style is mandatory in files with several functions, can be omitted otherwise. 

## Comments
* There's no such things as too many comments. Make sure everyone understands easily what your code does.