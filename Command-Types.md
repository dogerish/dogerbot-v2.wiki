# Using and Making Command Types
 A command type is a class that has no functionality as a command on its own, but defines certain characteristics of a type of command which will be used in multiple different commands. All command types should inherit from `BaseCmd`, and any class extending it should override its constructor by mapping the first argument to the arguments of super():
```js
constructor(baseArgs) { super(...baseArgs); }
```

## Making a Command Type
 All you need to do to make a command type is to make a class that extends the `BaseCmd` class. In the `call()` method, the particular behavior of this command type should be defined after calling `super.call()` and ensuring that it returned 0 (success). If it returns non-zero, this should do the same. Think of it as a chain of validation checks. If this command type clears the command to continue, the method should return zero.

## Using a Command Type
 Every sub-class of a `BaseCmd`, regardless of direct or indirect, should call the super's call method and validate that it returned zero before proceeding. If it returns non-zero, this should also return non-zero. If the child class or command should not execute, return non-zero.
