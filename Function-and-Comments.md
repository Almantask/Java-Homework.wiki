# Function

A function is a block of code called under some name.

## Syntax

### The most simple function

Every function must have 3 things: a return type, a name and a body. For example:

```java
int get1(){
  return 1;
}
```

The name of our function is `get1`. It returns `int`. Within the body (`{` and `}`) we return 1. Every function which returns a value must have a return statement within its body.

### No value return

Not all functions must return a value. Some function simply serves as an action. A function which does not return a value still needs a return type- `void`. For example:

```java
void printHello(){
  System.out.println("Hello");
}
``` 

This function returns no value (`void`) has a name `printHello` and just prints "Hello".

### Function with arguments

Often, a function takes 1 or more arguments. We can declare function arguments within the brackets `()` and the rest of the syntax is the same as declaring variables.

```java
int getWhatIsPassed(int a){
  return a;
}
```

This function returns whatever we pass to it.

```java
void printAandB(float a, int b){
  System.out.println(a + " " + b);
}
```

This prints whatever two numbers- a and b and print them both. Note that a and b were separated using a comma (`,`).

### Calling a function

A function can be called either with or without arguments, depending on how it was declared.

#### Paramterless

A function without arguments is called a parameterless function and can be called with empty brackets- `printHello();`

#### With parameters

A function with arguments can be called passing the arguments in brackets- `printAandB(1.0f, 2);`

### Function overloading

It's not possible to create two functions with the same name and arguments. However, if the arguments (either their types or their count) is different we create as many functions as we want. Such functions are called overloaded.

#### Example

We can either print a character:

```java
void print(char c){
  System.out.println(c);
}
```

or a string:

```java
void print(string s){
  System.out.println(s);
}
```

or an integer:

```java
void print(int i){
  System.out.println(i);
}
```

or an integer and a string:

```java
void print(int i, string s){
  System.out.println(i + s);
}
```

All three functions are valid functions because they are overloaded- they have the same name but different arguments.

## Comments

Comments are used to cancel code evaluation and be read as a note for a developer. In order to add a comment, use double slash- `//`. For example:

```java
// This is a comment! a is an integer.
int a = 1;
```

Comments can be multiline. Multiline comments start with a slash (`/`) and an asterisk (`*`) and end with an asterisk(`*`) and a slash (`/`). For example:

```java
/*
This is a mult
line
comment
Below is a. 
A is an integer.
*/
int a = 1;
```

## When to use functions?

A function is a great way not only to reduce code duplications (through reusable blocks of code) but also it's invaluable when we want to make code more readable. We can split a big function into smaller steps, reducing the complexity of each individual step. When writing a function try to keep it small and simple and all the parts which might not be related to just what it does- extract it elsewhere and just pass what you need as arguments.

Sometimes, you might be tempted to write a comment instead of splitting code in a function. Short-term- that's great, however as code grows old, comments might become outdated and sometimes even start lying. However, code does not lie. Prefer to write code which speaks for itself (compose big functions from smaller functions) rather than having big functions with explanations for blocks of code.

## Do you understand the topic?

- Create a function which 
  - reads name from console.
  - reads weight from console.
  - reads height from console.
  - calculates body-mass index.
  - prints name with body-mass index.
  - combines all together: reads your name, weight and height, then calculates body-mass index and then prints the result (with your name) to the console.