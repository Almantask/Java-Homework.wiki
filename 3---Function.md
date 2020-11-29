# Function

A function is a block of code called under some name.

## Syntax

### The most simple function

Every function must have 3 things: a return type, a name and a body. For example:

```java
public int get1(){ // body- start
  return 1;
} // body- end
```

The name of our function is `get1`. It returns `int`. Within the body (`{` and `}`) we return 1. Every functions which return a value must have a return statement.

### No value return

Not all functions must return a value. Some function simply serve as an action. A function which does not return a value still need a return type- a special one- `void`. For example:

```java
void printHello(){
  System.out.println("Hello");
}
``` 

This function returns no value (`void`) has a name `printHello` and just prints a "Hello".

### Function with arguments

Often, a function takes 1 or more arguments. We can declare function arguments within the brackets `()` and the rest of the syntax is the same as declaring variables.

```java
void int getWhatIsPassed()
```