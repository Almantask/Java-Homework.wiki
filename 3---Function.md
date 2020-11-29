# Function

A function is a block of code called under some name.

## Syntax

### The most simple function

Every function must have 3 things: a return type, a name and a body. For example:

```java
int get1(){ // body- start
  return 1;
} // body- end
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

A function with arguments can be called passing the arguments in brackets- `printAandB(1.0f, 2)`